# Khustar Hussain · Developer Profile Card

[View the live demo](https://khustar04.github.io/avefold-profile-card/)

## Overview

This responsive profile card introduces Khustar Hussain, a Java Backend Developer.
Visitors can read a short bio, explore his technical skills, download his resume,
and get in touch through GitHub, LinkedIn, or email.

The entire page lives in [index.html](index.html). The portrait, icons, and PDF
resume are embedded, so the card and resume remain available offline.

## Features

- **Responsive layout** adapts the skills and contact buttons to the available space, including when visitors enlarge the text.
- **Light and dark themes** follow the system preference on first visit and remember the visitor’s choice when browser storage is available.
- **Technical skills** cover Java, Spring Boot, PostgreSQL, Redis, Docker, and Git.
- **Resume download** saves the embedded PDF directly from the card.
- **Profile sharing** lets visitors copy the live URL or use their device’s share menu in supported browsers. If clipboard access is blocked, the page selects the link for manual copying.
- **Keyboard navigation** includes visible focus indicators and a share dialog that closes with Escape.

## Technologies used

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure, contact links, resume download, and native share dialog |
| CSS | Responsive grids, container queries, and theme colors |
| JavaScript | Theme switching, saved preferences, and sharing controls |
| Web Storage, Clipboard, and Web Share APIs | Browser integration for preferences, copying, and sharing |
| Inline SVG | Landscape illustration, button icons, and favicon |
| GitHub Pages | Static hosting from the `main` branch |

## Local setup

All you need is a modern web browser. No dependencies, build step, or local server are required.

1. [Download the repository as a ZIP](https://github.com/Khustar04/avefold-profile-card/archive/refs/heads/main.zip) and extract it, or clone it with Git.

   ```sh
   git clone https://github.com/Khustar04/avefold-profile-card.git
   cd avefold-profile-card
   ```

2. Open `index.html` in your browser.
3. Toggle the theme, download the resume, or open **Share Profile** to copy the public link.

The share button always points to the [live profile](https://khustar04.github.io/avefold-profile-card/), even when you open the file locally.

## Customization

Edit `index.html` and refresh the browser to preview changes. If you publish your own
copy, replace the profile details, contact links, embedded portrait, and PDF resume.
Update `link.value` in the sharing script to point to your own public URL.
