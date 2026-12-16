# Mohan Meesala — Personal Portfolio

<div align="center">

[![React](https://img.shields.io/badge/React-18.2-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-5.1-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

A responsive personal portfolio showcasing my work, technical expertise, achievements, and professional profile.

</div>

## About

This portfolio represents my journey as a Software Development Engineer and student at National Institute of Technology Durgapur. It is built as a modern single-page React application with route-based pages for my introduction, projects, and technical skills.

The interface uses a polished dark theme, blue gradients, glass-style cards, responsive navigation, and subtle motion effects.

## Features

- Responsive portfolio experience for mobile, tablet, and desktop
- Fixed navigation with desktop and mobile menus
- Hero introduction with resume, email, GitHub, LinkedIn, and project actions
- About section highlighting experience, strengths, recent work, and achievements
- Dedicated technical skills page with visual technology cards
- Project showcase for full-stack, AI, NLP, and data projects
- Social and contact links in the footer
- SPA routing with production-ready fallback configuration for Vercel
- Accessible icons and descriptive labels

## Tech Stack

| Category | Technologies |
| --- | --- |
| Frontend | React 18, React Router DOM |
| Build tooling | Vite 5 |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer |
| Icons | Lucide React |
| Fonts | Roboto |
| Deployment | Vercel |

## Pages

| Route | Page | Description |
| --- | --- | --- |
| `/` | Home | Introduction, biography, and achievement highlights |
| `/skills` | Skills | C, C++, React, Python, ML/AI, DevOps, and other technologies |
| `/projects` | Projects | Selected full-stack and artificial intelligence work |

## Featured Projects

### EventHub

A full-stack event management platform designed to simplify event coordination and help organizations manage events more efficiently.

- [View repository](https://github.com/mohanmeesala2005/EventHub.git)

### Intelligent ChatBot

A retrieval-augmented generation chatbot that combines information retrieval with generative AI to produce intelligent responses.

- [View repository](https://github.com/mohanmeesala2005/RAG_Chatbot.git)

### Twitter Sentiment Analysis

A natural language processing system that classifies and analyzes large-scale Twitter data to determine public sentiment.

- [View repository](https://github.com/mohanmeesala2005/Twitter_Sentiment_Analysis.git)

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- npm, which is included with Node.js

### Installation

```bash
# Clone the repository
git clone https://github.com/mmm1949/Portfolio.git

# Enter the project directory
cd Portfolio

# Install dependencies
npm install
```

### Development

```bash
npm run dev
```

Open `http://localhost:5173` in your browser. Vite will automatically reload the page when source files change.

### Production Build

```bash
npm run build
npm run preview
```

The production build is generated in `dist/`. `npm run preview` serves that build locally for verification.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server |
| `npm run build` | Creates an optimized production build |
| `npm run preview` | Locally previews the production build |

## Project Structure

```text
Portfolio/
├── images/
│   └── logo.png
├── src/
│   ├── components/
│   │   ├── Footer.jsx
│   │   ├── Navbar.jsx
│   │   ├── ProjectCard.jsx
│   │   └── SkillCard.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Projects.jsx
│   │   └── Skills.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── postcss.config.cjs
├── tailwind.config.cjs
├── vercel.json
└── vite.config.js
```

## Customization

- Update personal information and social links in [src/pages/Home.jsx](src/pages/Home.jsx).
- Edit project details and repository URLs in [src/pages/Projects.jsx](src/pages/Projects.jsx).
- Add or remove technologies in [src/pages/Skills.jsx](src/pages/Skills.jsx).
- Change navigation and branding in [src/components/Navbar.jsx](src/components/Navbar.jsx).
- Customize footer links in [src/components/Footer.jsx](src/components/Footer.jsx).
- Modify the Tailwind theme and global styles in [tailwind.config.cjs](tailwind.config.cjs) and [src/index.css](src/index.css).

## Deployment

The included [vercel.json](vercel.json) rewrites all routes to `index.html`, allowing React Router routes to work on direct visits and page refreshes.

To deploy with Vercel:

1. Push the repository to GitHub.
2. Import the repository in [Vercel](https://vercel.com/).
3. Keep the framework preset as **Vite**.
4. Use `npm run build` as the build command and `dist` as the output directory.
5. Deploy the project.

## Contributing

Suggestions and improvements are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/improvement`
3. Commit your changes: `git commit -m "Add improvement"`
4. Push the branch: `git push origin feature/improvement`
5. Open a pull request.

## License

No license has been declared for this repository. Copyright for the portfolio content remains with Mohan Meesala.

## Contact

- Email: [mohanmeesalawork@gmail.com](mailto:mohanmeesalawork@gmail.com)
- GitHub: [mohanmeesala2005](https://github.com/mohanmeesala2005)
- LinkedIn: [Mohan Meesala](https://www.linkedin.com/in/mohan-meesala-9b9936257/)
- X (Twitter): [@MohanMeesala05](https://x.com/MohanMeesala05/)
