# Frontend Mentor - Blog Preview Card Solution

This is my solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS).


## Overview

### The challenge

Users should be able to:

- View a blog preview card with an article image, category badge, publish date, title, description, and author info
- See a hover state on the article title

### Links

- Live Site: [frht-blog-preview-card.netlify.app](https://frht-blog-preview-card.netlify.app/)

### Screenshot

![Blog Preview Card](./assets/images/illustration-article.svg)

---

## My process

### Built with

- Semantic HTML5 (`<article>` element)
- CSS Flexbox
- HSL color values
- Responsive sizing with the CSS `min()` function
- [Figtree](https://fonts.google.com/specimen/Figtree) — Google Font

### What I learned

**Responsive card width without a media query**

Using the `min()` function keeps the card at a fixed width on large screens while gracefully shrinking on smaller ones:

```css
.card {
  width: min(384px, 90%);
}
```

**Hard offset shadow**

A zero-blur `box-shadow` with a solid border gives the card its bold, graphic look:

```css
.card {
  border: 1px solid hsl(0, 0%, 7%);
  box-shadow: 8px 8px 0px hsl(0, 0%, 7%);
}
```

**Full-viewport centering with Flexbox**

```css
body {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

---

## Author

- Frontend Mentor — [@ferhatber](https://www.frontendmentor.io/profile/ferhatber)
- Coded by **Ferhat Ber**
