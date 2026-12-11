# Frontend Mentor – FAQ Accordion

This is a solution to the FAQ Accordion challenge on [Frontend Mentor](https://www.frontendmentor.io/). The project is built with Vue 3 and Vite to practice reusable components, reactive state management, responsive layouts, and CSS transitions.

## Overview

### Features

- Responsive layout for desktop and mobile screens.
- Four FAQ items rendered dynamically with `v-for`.
- A single active FAQ item managed by the parent component.
- Dynamic plus and minus icons indicating the active state.
- Animated answer expansion using Vue's `Transition` component and CSS Grid.

### Screenshot

<!-- Add a screenshot after deployment, then uncomment the line below. -->
<!-- ![FAQ Accordion screenshot](./screenshots/desktop.png) -->

### Links

- [Source code](https://github.com/FuHoaiThu/FM-FAQ-accordion)
- Live site: Coming soon.
- Frontend Mentor solution: Coming soon.

## My process

### Built with

- HTML5
- CSS3 (Flexbox, Grid, custom properties, media queries)
- JavaScript (ES modules)
- Vue 3 (Composition API and `<script setup>`)
- Vite

### Project structure

```text
src/
├── assets/
│   ├── css/
│   │   └── styles.css
│   └── images/
├── components/
│   ├── Accordion.vue
│   └── FAQ.vue
├── App.vue
└── main.js
```

### What I learned

- Using props and custom events to communicate between parent and child components.
- Managing the active accordion item with `ref` and deriving its state with `computed`.
- Using Vue transitions and CSS Grid to animate content without a fixed height.
- Adapting typography, spacing, and background images for different screen sizes.

### Continued development

- Improve toggle behavior so that clicking the active question closes it, including correct handling of item ID `0`.
- Improve accessibility with `aria-expanded`, `aria-controls`, visible keyboard focus, and decorative icon attributes.
- Add hover states and verify keyboard navigation.
- Add automated component tests with Vitest.
- Consider pinning Vue to a stable release instead of the `rc` tag.

## Getting started

### Prerequisites

- Node.js `^22.18.0 || >=24.12.0` (as specified in `package.json`).
- npm

### Installation

```bash
git clone https://github.com/FuHoaiThu/FM-FAQ-accordion.git
cd FM-FAQ-accordion
npm ci
```

### Development

```bash
npm run dev
```

### Production build

```bash
npm run build
```

### Preview production build

```bash
npm run preview
```

## Author

- GitHub – [FuHoaiThu](https://github.com/FuHoaiThu)

## Acknowledgments

Thanks to Frontend Mentor for providing the challenge and design assets.
