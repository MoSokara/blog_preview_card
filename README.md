# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Frontend Mentor - Blog preview card solution](#frontend-mentor---blog-preview-card-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [Useful resources](#useful-resources)
    - [AI Collaboration](#ai-collaboration)
  - [Author](#author)
  - [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![screenshot](assets/images/screenshot.png)

### Links

- Solution URL: [blog preview card solution](https://github.com/MoSokara/blog_preview_card.git)
- Live Site URL: [live site](https://mosokara.github.io/blog_preview_card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties

### What I learned

Through this project, I improved:

- Writing clean and semantic HTML structure
- Using Flexbox for centering layouts
- Managing spacing and alignment properly
- Improving attention to UI details
- Understanding the importance of small design refinements

Example of a clean structure I focused on:

```html
<div class="card">
  <img
    class="blog-image"
    src="./assets/images/illustration-article.svg"
    alt="Web 3.0 image"
  />
  <div class="content">
    <span class="category">Learning</span>
    <span class="publish-date">Published 21 Dec 2023</span>
    <h1 class="title">HTML & CSS foundations</h1>
    <p class="description">
      These languages are the backbone of every website, defining structure,
      content, and presentation.
    </p>
  </div>
  <div class="author">
    <img
      class="userpic"
      src="./assets/images/image-avatar.webp"
      alt="Greg Hooper profile picture"
    />
    <span class="authorname">Greg Hooper</span>
  </div>
</div>
```
```css
.card {
    background-color: #fff;
    width: 384px;
    padding: 24px;
    border-radius: 20px;
    border: 1px solid #111;
    box-shadow: 8px 8px black;
    display: flex;
    flex-direction: column;
    gap: 24px;
    cursor: pointer;
    transition: 600ms ease;
}

.card:hover {
    box-shadow: 12px 12px black;
}

@media (max-width: 767px) {
    .card {
        width: 320px;
        padding: 16px;
    }
}
```

### Continued development

In future projects, I want to focus more on:

- Advanced CSS layouts
- UI/UX design principles
- Accessibility improvements
- Building larger real-world projects
- Mastering the MERN Stack

My goal is to become a professional Full-Stack Developer.

### Useful resources


- https://developer.mozilla.org/
  - Helped me understand semantic HTML and CSS properties clearly.

- https://css-tricks.com/
  - Great resource for mastering Flexbox and layout techniques.

- https://www.frontendmentor.io/
  - Best platform for practicing real-world frontend challenges.

### AI Collaboration

During this project, I used AI tools to:

- Review and improve README structure
- Refine project description wording
- Improve documentation clarity

AI helped me organize my ideas better and present my work professionally.

## Author

- Name - Mohamed Sokara
- Website - [MoSokara.github.io](https://mosokara.github.io/my_portfolio_webside/)
- Frontend Mentor - [@MoSokara](https://www.frontendmentor.io/profile/MoSokara)
- Twitter - [@Mo_Sokara](https://x.com/Mo_Sokara)

- GitHub - [@MoSokara](https://github.com/MoSokara)

- LinkedIn: [@mosokara](https://www.linkedin.com/in/mosokara)

## Acknowledgments

I want to give a special thanks to **Frontend Mentor** for providing this challenge and helping me improve my front-end skills.  

I also want to acknowledge the inspiration I got from studying other developers’ solutions and learning from their approaches.  

A big thank you to **myself** for staying consistent, practicing every day, and always aiming to improve my coding and design skills.  

Finally, gratitude to my family and friends for their support while I focus on learning and building projects.