# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge


Users should be able to:

- View the optimal layout for the site depending on their device's screen size.
- See hover and focus states for all interactive elements (attribution links in this case).


### Screenshot

![Design preview for the Four card feature section coding challenge](./images/preview-card-92.jpg)

### Links

- Solution URL: [Github](https://github.com/LifeWithSpencer/four-card-section.git)
- Live Site URL: [Netlify](https://four-card-section-9228.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup  
- CSS3 (Flexbox + Grid + Media Queries)  
- Google Fonts (Poppins)  
- Mobile (≤600px): Single-column stacked layout. 

### What I learned

While working on this project, I reinforced several important concepts:

Responsive Design with Media Queries:

I learned how to adjust layouts depending on screen sizes. For example, switching between flex and grid made it easier to control the number of columns:

```css
/* Desktop */
section {
  display: flex;
  gap: 50px;
  justify-content: center;
}

/* Mobile */
@media screen and (max-width: 600px) {
  section {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
  }
}

### Continued development

Going forward, I want to focus on:

- CSS Grid mastery – I used a mix of Flexbox and Grid in this project, but I’d like to get more comfortable with advanced grid layouts, such as nested grids and auto-fit/auto-fill techniques.  
- Accessibility – ensuring that my projects are fully usable with screen readers and keyboard navigation. For example, adding `aria-labels`, using semantic tags correctly, and improving color contrast.  
- Reusable CSS patterns – practicing CSS variables and utility classes to keep styles cleaner and more maintainable.  
- Performance optimization – exploring techniques like image optimization, responsive image, and reducing unnecessary CSS for faster load times.  
- Component-based thinking – preparing for future frameworks (React, Vue, etc.) by structuring my HTML/CSS in a modular and reusable way.  

This project was a good introduction to building responsive layouts, but I want to refine these areas to create more accessible, scalable, and professional web projects.

## Author

- Website - [Asafa Mahfuz Abiodun](https://github.com/LifeWithSpencer/four-card-section)
- Frontend Mentor - [@LifeWithSpencer](https://www.frontendmentor.io/profile/LifeWithSpencer)
- Twitter - [@lifewithspencer](https://x.com/lifewithspencer)

## Acknowledgments

I doph hat at Olamilekan @OlamilekanAdewuyi who joied me while I was doing this project for him to learn and also provided hints on where I was lagging to become better. I also appreciate SIYD-TECH @SIYD-TECH who helped while doing the responsiveness.

