# ACM AI-Assisted Web Engineering Programming Jam 2026

Welcome to the official documentation for the **ACM AI-Assisted Web Engineering Programming Jam 2026** at Prince Sultan University.

This event introduces students to a complete AI-assisted web-development workflow—from planning and application development to database integration, debugging, deployment, and production verification.

## Event Website

Visit the official event website:

[acmchapter-psu.github.io/acm-programming-jam-2026](https://acmchapter-psu.github.io/acm-programming-jam-2026/)

## Workshop Program

### Day 1 — Planning and Development Workflow

Learn how to:

- Turn an idea into clear requirements
- Identify users, data, actions, and scope
- Design the application structure
- Set up GitHub and Visual Studio Code
- Create a React and TypeScript project using Vite
- Use AI effectively during development

[Open Day 1 Workshop](https://acmchapter-psu.github.io/acm-programming-jam-2026/workshop-day-01.html)

### Day 2 — Full-Stack Development and Debugging

Learn how to:

- Connect a frontend application to Firebase
- Implement authentication
- Store persistent data in Cloud Firestore
- Associate database records with their owners
- Configure Firestore security rules
- Debug real application failures using Browser DevTools

[Open Day 2 Workshop](https://acmchapter-psu.github.io/acm-programming-jam-2026/workshop-day-02.html)

### Day 3 — Deployment, Discovery, and Optimization

Learn how to:

- Prepare an application for production
- Deploy through Vercel
- Understand GitHub Pages as an alternative
- Configure a custom domain through Cloudflare DNS
- Enable and verify HTTPS
- Submit a sitemap to Google Search Console
- Evaluate and improve performance

[Open Day 3 Workshop](http://acmchapter-psu.github.io/acm-programming-jam-2026/workshop-day-03.html)

## Demonstration Project

The workshops use a **University Portal** as the recorded development example.

The application demonstrates:

- Student account creation and sign-in
- Course discovery
- Course enrollment
- Study-task management
- Firebase Authentication
- Persistent Firestore data
- User-owned database records
- Secure database rules
- Production deployment

[View the University Portal repository](https://github.com/Shoug-Alomran/University-Portal)

[Open the deployed University Portal](https://university-portal.shoug-tech.com/)

## Hosting Options

### Vercel — Recommended Workshop Path

Use Vercel when you want:

- Simple React and Vite deployment
- Environment-variable management
- Automatic deployment after GitHub pushes
- Preview deployments
- Straightforward custom-domain configuration

### GitHub Pages — Static Hosting Alternative

Use GitHub Pages for static websites that do not require a server runtime.

When using GitHub Pages with a custom domain, configure the required GitHub Pages DNS records in Cloudflare. Do not point the same hostname to both GitHub Pages and Vercel.

> Cloudflare manages the DNS records. Vercel or GitHub Pages hosts the application.

## Repository Structure

```text
workshop-content/
├── day-one/
│   ├── assets/
│   └── day-1-planning-development-workflow.html
├── day-two/
│   ├── assets/
│   └── day-2-full-stack-development-debugging.html
└── day-three/
    ├── assets/
    └── day-3-deployment-discovery-optimization.html
```

## Participant Preparation

Participants should have:

- A GitHub account
- Visual Studio Code
- Git
- Node.js and npm
- A modern web browser
- A Firebase account
- A Vercel account
- Access to an AI coding assistant

## Recommended Wiki Pages

- [Workshop Overview](Workshop-Overview)
- [Day 1 — Planning and Development](Day-1)
- [Day 2 — Firebase and Debugging](Day-2)
- [Day 3 — Deployment and Optimization](Day-3)
- [University Portal Demo](University-Portal-Demo)
- [Software Setup](Software-Setup)
- [Troubleshooting](Troubleshooting)
- [Frequently Asked Questions](FAQ)

## Important Reminder

AI should support your reasoning—not replace it. Participants remain responsible for understanding, reviewing, testing, and explaining the code they submit.