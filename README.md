# Personal Developer Portfolio

## Introduction

Personal portfolio for **Nishkarsh Varshney**, a Software Engineer and Full Stack Developer based in India. The site presents a concise profile, technical interests, selected projects, and contact links in a responsive single-page experience.

## Project overview

The portfolio is a static website built as a single HTML document with embedded CSS and JavaScript. It includes an Overview landing section, an Expertise section with skills and featured projects, and a Connect section. The supplied portrait is stored locally in `assets/`.

## Purpose

Created for the **AveFold Software Engineer Practical Assignment**.

## Key features

- Responsive Overview, Expertise, and Connect sections with section navigation.
- Interactive developer profile card with portrait, skill badges, availability status, and social links.
- Light and dark themes, with the selected theme saved in browser storage and an animated theme transition where supported.
- Expandable search over profile information, skills, projects, and contact details.
- Hold-to-copy email control with a visible hold progress indicator; regular email links remain available.
- Profile actions menu, favorite control, and downloadable vCard contact card.
- Featured project cards with technology badges.
- Motion effects that respect the `prefers-reduced-motion` setting; cursor-based effects are limited to fine-pointer devices.

## Technologies used

- HTML5
- CSS3 (custom properties, Grid, Flexbox, responsive media queries, and animations)
- Vanilla JavaScript
- Inline SVG icons
- Browser APIs including `localStorage`, Clipboard API, `matchMedia`, and the View Transitions API with a fallback

No framework, package manager, build step, or third-party runtime dependency is required.

## Technical skills showcased

The Expertise section groups the listed skills as follows:

- **Programming:** C++, Python, JavaScript, SQL
- **Frontend:** HTML, CSS, React.js, Next.js, TypeScript
- **Backend:** Node.js, Express.js, REST APIs
- **Databases and tools:** PostgreSQL, MongoDB, Redis, Docker, Git, Figma
- **AI and machine learning:** Machine Learning, Natural Language Processing, AI/ML fundamentals

## Featured projects

- **Distributed Job Scheduler** - scheduling and queue-processing project. Technologies: TypeScript, Node.js, Express, BullMQ, Redis, PostgreSQL, Docker.
- **Fake News Detection** - news classification project using logistic regression and natural language processing. The project card reports approximately **98.6% accuracy**. Technologies: Python, Machine Learning, Logistic Regression, NLP.
- **Minimal LLM Gateway** - API gateway project combining routing, relational storage, caching, and container tooling. Technologies: Node.js, TypeScript, Express, PostgreSQL, Redis, Docker.

Project cards currently describe the projects and their technology stacks; repository URLs are not included.

## Project structure

```text
Avefold-Assignment/
|-- index.html           # Page markup, styles, and client-side behavior
|-- README.md            # Project documentation
|-- .gitignore           # Local/editor/build files excluded from Git
`-- assets/
    `-- profile.png      # Profile photograph
```

## Installation and setup

1. Clone or download this repository.
2. Keep `assets/profile.png` alongside `index.html` in the documented structure.
3. No dependency installation is needed.

## How to run locally

You can open `index.html` directly in a modern browser. Alternatively, from the project directory run a local static server:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Browser compatibility

The site uses standard HTML, CSS Grid/Flexbox, and modern JavaScript/browser APIs. The theme transition has a fallback when the View Transitions API is unavailable, and clipboard actions report when clipboard access is unavailable. The project was inspected locally for its script syntax, unique element IDs, and local asset references; a fresh cross-browser interactive test was not completed as part of repository preparation. Use a current version of Chrome, Edge, Firefox, or Safari for the intended experience.

## Screenshots

<img width="1250" height="688" alt="Screenshot 2026-12-19 171056" src="https://github.com/user-attachments/assets/8a096a53-bd85-4945-b19b-97703db10283" />

<img width="1197" height="666" alt="Screenshot 2026-12-19 171108" src="https://github.com/user-attachments/assets/c54bdd1b-a1c6-49a4-a613-bd1c28899902" />

<img width="1195" height="681" alt="Screenshot 2026-12-19 171117" src="https://github.com/user-attachments/assets/9c34ce12-e7f5-4996-bd2d-f5ecdfc1bddf" />

<img width="1134" height="658" alt="Screenshot 2026-12-19 171125" src="https://github.com/user-attachments/assets/1c493bfd-a483-464f-8c7a-bf4588c8f99f" />


## Author information

- **Name:** Nishkarsh Varshney
- **Role:** Software Engineer | Full Stack Developer
- **Location:** India

## Contact and social links

- **Email:** [nishkarsh.2.v@gmail.com](mailto:nishkarsh.2.v@gmail.com)
- **GitHub:** [github.com/Nishkarshhhhh](https://github.com/Nishkarshhhhh)
- **LinkedIn:** [linkedin.com/in/nishkarshvarshney18](https://www.linkedin.com/in/nishkarshvarshney18/)
