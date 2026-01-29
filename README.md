# Frontend Mentor - Profile card component solution

This is a solution to the [Profile card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/profile-card-component-cfArpWshJ).  
Frontend Mentor challenges help improve front-end skills by building realistic projects.

---

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

---

## Overview

### The challenge

- Build out the profile card component to match the provided design
- Ensure the layout is responsive across different screen sizes
- Implement clean, semantic HTML and maintain accessibility best practices

### Screenshot

![Profile card component screenshot](./screenshot.jpg)



### Links

- Solution URL: https://github.com/Srushti282005/profile-card-component
- Live Site URL: https://srushti282005.github.io/profile-card-component/

---

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (variables)
- Flexbox
- Mobile-first workflow
- Accessible HTML (ARIA-friendly, decorative images hidden)

---

### What I learned

While working on this project, I improved my understanding of:

- Structuring layouts by thinking in **boxes and components**
- Using **absolute positioning** correctly for decorative background images
- Creating overlapping elements (profile image over card header)
- Writing cleaner, more maintainable CSS using **custom properties**
- Applying basic **accessibility best practices**, such as:
  - Proper `alt` text
  - Hiding decorative images from screen readers
  - Maintaining readable color contrast

Example CSS I’m proud of:

```css
.stats {
  display: flex;
  justify-content: space-evenly;
  padding: 20px 0;
  border-top: 1px solid var(--gray-100);
}
```
### Continued development

In future projects, I want to continue improving my responsive design skills and focus more on accessibility and writing clean, reusable CSS.


### Useful resources

- [MDN Web Docs – CSS Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout)  
  This helped me understand how to align and space elements horizontally for the stats section.

- [MDN Web Docs – CSS Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/position)  
  Helped me correctly position background SVGs and overlap the profile image using absolute positioning.

---

## Author

Name – Srushti Surana
Frontend Mentor – https://www.frontendmentor.io/profile/Srushti282005
