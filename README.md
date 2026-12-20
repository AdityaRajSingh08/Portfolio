# Aditya Raj Singh — Portfolio

My personal portfolio site: a single-page React app showing my projects, certificates and resume, with a way to contact me.

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white)

## Pages

| Route | What's there |
|---|---|
| `/` | Intro and highlights |
| `/about` | Background, education (B.Tech CSE, Lovely Professional University) and skills |
| `/projects` | Project cards: Book Nest, Video Streaming Backend, AI Code Explainer, AI Math Solver and more |
| `/certificates` | Certifications, linked to Credly |
| `/contact` | Email, LinkedIn and GitHub |

The resume opens in a modal from anywhere on the site, and a copy is served from `public/Aditya_Raj_Singh_CV.html`.

## Tech

- **React 19** with **React Router 7**: a shared layout (navbar + footer) with nested routes
- **Vite 8** for the dev server and build
- **tsParticles** for the animated background
- **lucide-react** for icons
- Plain CSS, one stylesheet per page and component

## Run locally

```bash
npm install
npm run dev      # http://localhost:5173
```

```bash
npm run build    # production build in dist/
npm run preview  # serve the build locally
npm run lint
```

## Project structure

```
src/
├── components/   # Layout, Navbar, Footer, ResumeModal, ParticleBackground
├── pages/        # Home, About, Projects, Certificates, Contact
├── styles/       # Shared styles
├── App.jsx       # Routes
└── main.jsx      # Entry point
```

## Contact

[LinkedIn](https://www.linkedin.com/in/adi-singh001) · [GitHub](https://github.com/AdityaRajSingh08)
