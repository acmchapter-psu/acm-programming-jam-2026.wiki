# Day 3 — Deployment and Optimization

## Objective

Day 3 explains how to move an application from local development into a production environment.

## Topics

- Production preparation
- Vercel deployment
- GitHub Pages deployment
- Environment variables
- Cloudflare DNS
- Custom domains
- HTTPS verification
- Search-engine discovery
- Sitemap submission
- Performance evaluation
- Production testing

## Before Deployment

Confirm that:

- The application runs locally
- The production build completes
- Authentication works
- Database operations work
- Environment variables are configured
- No sensitive credentials were committed
- The latest changes were pushed to GitHub

## Hosting Options

### Vercel — Recommended Workshop Path

Use Vercel when you want:

- Simple React and Vite deployment
- Production environment variables
- Automatic deployments from GitHub
- Preview deployments
- Straightforward custom-domain configuration

### GitHub Pages — Static Hosting Alternative

Use GitHub Pages when:

- The project produces static files
- A server runtime is not required
- You want free hosting connected directly to GitHub
- You are comfortable configuring the correct base path and routing

> Cloudflare manages the DNS records. Vercel or GitHub Pages hosts the website.

Do not point the same hostname to both Vercel and GitHub Pages.

## Deployment Workflow

1. Test the application locally.
2. Commit the final changes.
3. Push the changes to GitHub.
4. Import the repository into the selected hosting platform.
5. Configure production environment variables.
6. Deploy the application.
7. Test the production URL.
8. Configure the custom domain.
9. Update Cloudflare DNS.
10. Verify HTTPS.
11. Test authentication and database operations again.

## Discovery Workflow

1. Add accurate page titles.
2. Add meta descriptions.
3. Create `robots.txt`.
4. Create `sitemap.xml`.
5. Verify the domain in Google Search Console.
6. Submit the sitemap.
7. Allow time for search engines to crawl the website.

## Optimization Workflow

1. Test the deployed website using PageSpeed Insights.
2. Identify the most important problems.
3. Optimize large images and unnecessary resources.
4. Improve accessibility and metadata.
5. Commit and redeploy the improvements.
6. Run the performance test again.

## Workshop Content

[Open the complete Day 3 workshop](http://acmchapter-psu.github.io/acm-programming-jam-2026/workshop-day-03.html)