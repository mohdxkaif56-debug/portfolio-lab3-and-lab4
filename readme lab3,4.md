# Lab 3 - Responsive Portfolio Website

This is my Lab 3 assignment. I took my Lab 2 portfolio page and improved it
using Flexbox, CSS Grid, animations, hover effects and media queries so that it
works on desktop, tablet and mobile.

## What is on the page
- Header with navigation links
- Hero section with animated "Full Stack Developer" text and profile image on the right
- About, Skills, Projects and Contact sections
- Footer and a "Back to Top" button

## Files
- `index.html` - page structure
- `style.css` - all the styling
- `images/profile.svg` - profile picture (replace with my own photo)

## How to run
1. Download or clone this repository
2. Open `index.html` in a browser

## How to check the responsive behavior
Open the page, press `F12` to open DevTools and click the device toolbar icon
(or press `Ctrl + Shift + M`). Then resize the screen.

Breakpoints tested:
| Screen width | What changes |
|---|---|
| Above 768px (desktop) | Hero text left, image right. Skills in 3 columns, projects in 2 columns |
| 768px and below (tablet) | Smaller heading and image. Skills in 2 columns |
| 480px and below (mobile) | Text moves above the image. Skills and projects stack in 1 column |

## Concepts used
- Flexbox: header, hero section, contact form
- Grid: skills and projects
- Animations: color changing text (`@keyframes`) and fade-in sections
- Relative units: `rem`, `%` and `fr`
- Hover effects on buttons, links, skill cards and project cards
