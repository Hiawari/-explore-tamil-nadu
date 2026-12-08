# Explore Tamil Nadu

A simple, responsive one-page website introducing a few destinations and cultural highlights in Tamil Nadu.

## Features
- Responsive navigation, hero section, destination cards and culture section.
- Separate desktop and mobile layouts using a CSS media query.
- Images use `max-width: 100%` and `object-fit: cover` to stay inside their containers.
- No JavaScript or external frameworks required.

## How to run
1. Download or clone this repository.
2. Open the `index.html` file in a web browser.
3. Resize the browser or use developer tools to check the mobile layout at **375px** wide.

## Files
- `index.html` — complete website structure and CSS styles.

## Design decisions
The page uses a three-column destination layout on wider screens and a single-column layout on screens up to 700px. The navigation wraps on smaller screens. CSS `box-sizing: border-box`, responsive grids, and image width limits help prevent horizontal overflow.

## Image note
The page loads illustrative photographs from Unsplash over the internet. An internet connection is needed to display them.
