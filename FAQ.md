# Frequently Asked Questions

This page answers common questions about the **ACM AI-Assisted Web Engineering Programming Jam 2026**, its workshops, tools, and demonstration project.

## General Questions

### What is the ACM AI-Assisted Web Engineering Programming Jam?

It is a practical programming event that teaches participants how to plan, develop, debug, secure, deploy, and optimize a web application with support from AI coding assistants.

The workshop follows a complete development journey:

1. Planning and requirements
2. Frontend development
3. Authentication and persistent data
4. Testing and debugging
5. Deployment
6. Domain configuration
7. Search discovery
8. Performance optimization

---

### Who can participate?

The event is designed for university students interested in:

- Web development
- Software engineering
- Artificial intelligence
- Programming
- User-interface development
- Databases
- Deployment and cloud services

Beginners are welcome, but participants should complete the [Software Setup](Software-Setup) before the workshop.

---

### Is previous programming experience required?

Advanced experience is not required. However, familiarity with basic programming concepts will make the workshop easier to follow.

Participants should be willing to:

- Read code
- Follow technical instructions
- Investigate errors
- Ask questions
- Test their work
- Learn unfamiliar tools

---

### What will participants build?

The recorded demonstration follows the development of a **University Portal**.

The portal includes features such as:

- Account creation
- User sign-in
- Course discovery
- Course enrollment
- Study-task management
- Persistent user data
- Secure user-owned records

Participants may create a different application as long as it follows the event requirements.

---

### Where can I find the workshop content?

- [Day 1 — Planning and Development](Day-1)
- [Day 2 — Firebase and Debugging](Day-2)
- [Day 3 — Deployment and Optimization](Day-3)
- [University Portal Demo](University-Portal-Demo)
- [Software Setup](Software-Setup)
- [Troubleshooting](Troubleshooting)

The complete workshop content is also available on the official event website:

[Open the Programming Jam website](https://ai-programming-jam.shoug-tech.com/)

---

## AI-Assisted Development

### Can participants use an AI coding assistant?

Yes. AI-assisted development is a central part of the event.

Participants may use AI to:

- Generate starter code
- Explain unfamiliar code
- Suggest application structures
- Identify errors
- Propose corrections
- Create test cases
- Review requirements
- Improve accessibility
- Refactor code
- Draft technical documentation

Usage must follow the official event and competition rules.

---

### Can AI build the entire application?

AI can help produce large portions of an application, but participants remain responsible for the final result.

Participants must still:

- Define the requirements
- Review generated code
- Confirm that the code is appropriate
- Test every important feature
- Protect user data
- Investigate errors
- Explain the application
- Verify the deployed result

---

### Do participants need to understand every generated line?

Participants should understand the purpose of the generated code, its important components, the data it processes, and how it affects the application.

They should also be able to explain:

- What the feature does
- Why the code is needed
- Where data is stored
- How authentication works
- How access is protected
- How the feature was tested

---

### What should I include in an effective AI prompt?

A useful development prompt should include:

- The application purpose
- The intended users
- Required features
- Required data
- Technical stack
- Design expectations
- Scope limitations
- Existing code or errors
- The expected output
- Testing requirements

Avoid prompts such as:

```text
Build my website.
```

Provide enough context for the assistant to understand the problem.

---

### What should I do if AI-generated code does not work?

Do not repeatedly ask for unrelated rewrites.

Instead:

1. Reproduce the problem.
2. Copy the complete error message.
3. Identify the action that caused it.
4. Check the Browser Console.
5. Check the terminal.
6. Provide the relevant code.
7. Ask for an explanation of the cause.
8. Apply one focused correction.
9. Test again.

See the [Troubleshooting](Troubleshooting) page for more guidance.

---

## Development Environment

### What software is required?

Participants should have:

- Visual Studio Code
- Git
- Node.js and npm
- A modern web browser
- Access to a terminal
- A GitHub account
- A Firebase account
- A Vercel account
- Access to an AI coding assistant

See [Software Setup](Software-Setup) for installation instructions.

---

### Why are Node.js and npm required?

Node.js runs the development tools used by the application.

npm installs and manages project packages, including:

- React
- Vite
- Firebase
- Development tools
- Other application dependencies

---

### Why is Visual Studio Code used?

Visual Studio Code provides:

- Code editing
- An integrated terminal
- Git integration
- Extensions
- Error highlighting
- Project navigation
- Debugging support

Participants may use another editor, but workshop demonstrations use Visual Studio Code.

---

### Why are Git and GitHub required?

Git tracks changes made to the project.

GitHub stores the repository remotely and allows it to connect with services such as Vercel and GitHub Pages.

The usual workflow is:

```text
Edit → Test → Commit → Push → Deploy
```

---

### Why does Vite use a different localhost port?

The default port may already be in use.

For example, Vite may change:

```text
http://localhost:5173/
```

to:

```text
http://localhost:5174/
```

Open the exact address displayed in the terminal.

---

## Firebase and Firestore

### Why is Firebase used?

Firebase provides services that allow participants to add backend features without creating a traditional backend server.

The workshop uses Firebase for:

- User authentication
- Persistent Cloud Firestore data
- User ownership
- Security-rule demonstrations

---

### Is the Firebase API key secret?

Firebase web configuration values identify the Firebase project, but they do not replace application security.

Access must still be protected using:

- Firebase Authentication
- Firestore security rules
- Correct authorization logic

Never expose private service-account credentials or server secrets.

---

### What is the difference between authentication and authorization?

**Authentication** confirms who the user is.

**Authorization** determines what that user is allowed to access or change.

Firebase Authentication handles identity, while Firestore security rules enforce database permissions.

---

### Why is Firestore empty?

An empty Firestore database means a successful document write has not occurred.

Possible causes include:

- The create action was not triggered
- The user is not signed in
- The application is connected to the wrong Firebase project
- The Firestore rules blocked the request
- The application only updated local state
- A runtime error stopped the request

Open Browser DevTools and repeat the action while monitoring the Console.

---

### Why does Firestore say “Missing or insufficient permissions”?

Firestore security rules rejected the operation.

Check that:

- The user is authenticated
- The rules were published
- The collection path is correct
- The required ownership field exists
- The ownership field matches the authenticated user's UID

---

### What is `ownerId`?

`ownerId` identifies which authenticated user owns a Firestore document.

Example:

```javascript
{
  title: "Complete the workshop",
  completed: false,
  ownerId: user.uid
}
```

Firestore rules can compare `ownerId` with the current user's UID to prevent users from accessing another user's private records.

---

### Why does data disappear after refreshing?

The data may only be stored in React state or browser memory.

Persistent data must be:

1. Written to Cloud Firestore
2. Read from Firestore when the application loads
3. Displayed using the returned Firestore documents

---

### Do Firestore rules need to be published?

Yes. Editing rules does not activate them automatically.

After changing the rules, select:

```text
Publish
```

Then repeat the operation that previously failed.

---

### Why do `.env` changes not appear?

Vite reads environment variables when the development server starts.

After changing `.env`:

1. Save the file.
2. Stop the development server.
3. Start it again:

```bash
npm run dev
```

For Vercel, update the production environment variables and redeploy.

---

### Should `.env` be uploaded to GitHub?

Normally, `.env` should not be committed.

Add it to `.gitignore`:

```gitignore
.env
.env.*
```

Use the hosting platform's environment-variable settings for production.

---

## Deployment and Hosting

### Should I use Vercel or GitHub Pages?

**Vercel is the recommended workshop option.**

Use Vercel when you want:

- Simple React and Vite deployment
- Environment-variable management
- Automatic deployments
- Preview deployments
- Easier single-page application routing

Use GitHub Pages when:

- The website is entirely static
- A server runtime is not required
- You are comfortable configuring Vite paths
- You want deployment directly through GitHub

---

### Is Cloudflare hosting the website?

Not necessarily.

In this workshop:

- Vercel or GitHub Pages hosts the website
- Cloudflare manages the DNS records
- The custom domain directs visitors to the selected host

---

### Can I use Vercel and GitHub Pages simultaneously?

You may keep separate deployments, but the same hostname should not point to both platforms.

For example:

```text
portal.example.com → Vercel
```

and:

```text
portal-github.example.com → GitHub Pages
```

Do not configure the same hostname for both.

---

### Why does Vercel show “Invalid Configuration”?

The custom-domain DNS records may not match the values provided by Vercel.

Check that:

- The DNS record type is correct
- The record name is correct
- The target value matches
- Conflicting records were removed
- Cloudflare's proxy setting is correct
- Enough time was allowed for DNS propagation

---

### Why is HTTPS not available yet?

The hosting platform normally issues an HTTPS certificate after it verifies the DNS configuration.

Check that the domain displays a valid configuration, then allow additional time for certificate issuance.

---

### Do I need a custom domain?

No. Vercel and GitHub Pages provide default deployment URLs.

A custom domain is useful for:

- Professional presentation
- Branding
- Easier sharing
- Demonstrating DNS and HTTPS configuration

---

## Workshop Videos

### Where are the workshop videos hosted?

Workshop videos may be uploaded to YouTube as **Unlisted** videos and embedded inside the workshop website.

---

### Why use an unlisted YouTube video?

An unlisted video:

- Can be embedded on the website
- Does not normally appear in public search results
- Can be watched by anyone with the link
- Provides reliable playback
- Supports different playback qualities
- Avoids consuming the website's hosting storage

---

### Should the video be private?

No. A private YouTube video normally requires each viewer to be individually authorized.

Use **Unlisted** when students need to watch it through the workshop website without individual invitations.

---

### Can Google Drive be used instead?

Yes, but YouTube is generally more suitable for embedded workshop videos.

Google Drive playback may depend on sharing permissions, third-party cookies, and traffic limits.

---

## Search and Performance

### Why should a sitemap be submitted?

A sitemap helps search engines discover the important pages on the website.

Submitting it does not guarantee immediate ranking or indexing.

---

### Why does the website not appear on Google immediately?

Search engines need time to:

- Discover the website
- Crawl its pages
- Process its content
- Decide whether to index it

This may take time even after the sitemap is submitted.

---

### What is PageSpeed Insights?

PageSpeed Insights evaluates the website in areas such as:

- Performance
- Accessibility
- Best practices
- Search-engine optimization

Participants should use the results to prioritize meaningful improvements.

---

### Does a score of 100 mean the website is perfect?

No. Automated tools cannot evaluate every aspect of an application.

A good website must also be:

- Functional
- Secure
- Understandable
- Accessible
- Responsive
- Consistent with its requirements
- Tested by real users

---

## Competition and Submission

### What should participants test before submitting?

Test:

- Page loading
- Navigation
- Authentication
- Account creation
- Sign-out
- Data creation
- Data persistence
- Data ownership
- Error handling
- Mobile layout
- Production environment variables
- Custom domain
- HTTPS
- Browser Console
- Network requests

---

### What should participants submit?

Follow the official competition instructions.

Participants may be asked to provide:

- GitHub repository
- Deployed website URL
- Application description
- Feature summary
- Screenshots
- Demonstration video
- Technical explanation

---

### What happens if the application only works locally?

The deployment is incomplete.

Check:

- Production build
- Hosting environment variables
- Firebase configuration
- Firebase authorized domains
- Firestore rules
- Deployment logs
- Browser Console errors on the production website

---

## Getting Help

### What information should I provide when asking for help?

Provide:

- What you were trying to do
- What you expected
- What happened instead
- The complete error message
- A screenshot
- Browser Console output
- Terminal output
- Relevant code
- Steps needed to reproduce the problem

Avoid reporting only:

```text
It does not work.
```

Specific evidence makes the problem easier to diagnose.

## Related Pages

- [Workshop Overview](Workshop-Overview)
- [Software Setup](Software-Setup)
- [Troubleshooting](Troubleshooting)
- [Day 1 — Planning and Development](Day-1)
- [Day 2 — Firebase and Debugging](Day-2)
- [Day 3 — Deployment and Optimization](Day-3)
- [University Portal Demo](University-Portal-Demo)