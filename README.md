# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- BEM (Block Element Modifier) methodology
- CSS custom properties (CSS variables)
- Flexbox
- CSS `clamp()` for fluid responsive design without media queries
- Google Fonts (Outfit & Young Serif)
- Mobile-first workflow

### What I learned

This project deepened my understanding of creating accessible and responsive layouts using modern CSS techniques.

**Responsive Typography Without Media Queries:**
I learned how to create fluid, scalable typography using the `clamp()` function, which automatically adjusts font sizes based on viewport width:

```css
.recipe__title {
  font-size: clamp(2.25rem, 5vw, 2.5rem);
}
```

**BEM Methodology for Complex Components:**
Working with nested components like the nutrition table and preparation time section helped me understand when to create new blocks vs. using modifiers:

```html
<section class="recipe__prep-time prep-time">
  <h2 class="prep-time__title">Preparation time</h2>
  <ul class="prep-time__list">
    <li class="prep-time__item">...</li>
  </ul>
</section>
```

**Custom List Styling:**
I created custom bullet points and numbered lists using CSS pseudo-elements and counters:

```css
.recipe__ordered-item::before {
  content: counter(step-counter) ".";
  position: absolute;
  left: 0;
  color: var(--color-brown-800);
  font-weight: 700;
}
```

**CSS Custom Properties for Design Systems:**
Using CSS variables made it easy to maintain a consistent color scheme throughout the project:

```css
:root {
  --color-stone-100: hsl(30, 54%, 90%);
  --color-brown-800: hsl(14, 45%, 36%);
  --color-rose-800: hsl(332, 51%, 32%);
}
```

### Continued development

Areas I want to focus on in future projects:

- **Advanced CSS Grid Layouts** - Exploring CSS Grid for more complex recipe card layouts with multiple columns
- **CSS Container Queries** - Using container queries for component-level responsiveness
- **Accessibility Testing** - Using screen readers and keyboard navigation to ensure full accessibility
- **Print Styles** - Adding print-specific CSS for recipe cards that can be printed
- **Dark Mode** - Implementing a dark mode toggle using CSS custom properties


## Author

- Website - [Vincent Ochieng](https://www.your-site.com)
- Frontend Mentor - [@VIN9CENT](https://www.frontendmentor.io/profile/VIN9CENT)
- LinkedIn - [Vincent Ochieng](https://www.linkedin.com/in/vincent-ochieng-406076257/)
- GitHub - [@VIN9CENT](https://github.com/VIN9CENT)