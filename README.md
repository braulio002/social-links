# Social Links Profile

A responsive social links profile card built as a practice project for improving my HTML and CSS fundamentals. The project was provided by Frontend Mentor.

## Overview

This project displays a centered card containing a profile image, user details, and a list of social links with hover/focus states.
The goal was to practice layout structure, responsive design, and accessibility best practices.

## What I Learned

- Media queries – I used a `@media` rule to make the link buttons full‑width on screens smaller than 400px. Before this, I didn’t fully understand how media queries work, but now I see why they’re essential for mobile‑first design.
- Using `<ul>` for links – Wrapping the social links in an unordered list improves accessibility. Screen readers announce the list structure, making it clear that these are grouped interactive elements.
- Adding a `<header>` – I wrapped the profile image and user details in a `<header>` element to semantically group  the introductory content of the card.
- CSS custom properties – Using variables for colors made it easy to maintain consistent styling.
- Flexbox centering – Centering the card on the page with `display: flex` on the `body` was simple and effective.

## Technologies Used

- HTML5
- CSS3

## How to View

Open `https://braulio002.github.io/social-links/` in your browser.

## Future Improvements

- Add smooth transitions and subtle animations on link hover
- Explore using :focus-visible for better focus styling
- Make the profile image size responsive with max-width