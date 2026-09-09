# Software Setup

Complete this setup before attending the **ACM AI-Assisted Web Engineering Programming Jam**.

## Required Accounts

Create accounts for the following services:

- [GitHub](https://github.com/)
- [Firebase](https://firebase.google.com/)
- [Vercel](https://vercel.com/)
- An AI coding assistant

> Keep Your GitHub, Firebase, and Vercel accounts should use an email address that you can access during the workshop.

---

## Required Software

### 1. Visual Studio Code

Visual Studio Code is the code editor used during the workshop.

[Download Visual Studio Code](https://code.visualstudio.com/)

After installing it:

1. Open Visual Studio Code.
2. Complete the initial setup.
3. Open the **Extensions** panel.
4. Install the recommended extensions listed below.

---

### 2. Git

Git tracks changes made to the project and connects the local project to GitHub.

[Download Git](https://git-scm.com/downloads)

After installing Git, open the Visual Studio Code terminal and run:

```bash
git --version
```

A version number should appear.

Configure your Git identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use the same email address connected to your GitHub account.

---

### 3. Node.js and npm

Node.js allows JavaScript development tools to run on your computer. npm is included with Node.js and is used to install project packages.

Install the current **Long-Term Support (LTS)** version:

[Download Node.js](https://nodejs.org/)

After installation, close and reopen Visual Studio Code.

Verify the installation:

```bash
node --version
npm --version
```

Both commands should display version numbers.

---

### 4. A Modern Web Browser

Use a modern browser with developer tools, such as:

- [Google Chrome](https://www.google.com/chrome/)
- [Microsoft Edge](https://www.microsoft.com/edge/)
- [Mozilla Firefox](https://www.mozilla.org/firefox/)

Google Chrome is recommended for following the workshop demonstrations.

---

## Recommended Visual Studio Code Extensions

Open the **Extensions** panel in Visual Studio Code and install:

### ESLint

Identifies JavaScript and TypeScript problems while you write code.

### Prettier — Code Formatter

Automatically formats code to maintain a consistent style.

### GitHub Pull Requests and Issues

Adds GitHub integration to Visual Studio Code.

### GitLens

Provides additional Git history and code-change information.

### Error Lens

Displays warnings and errors directly beside the affected code.

> These extensions are recommended but are not required to create the application.

---

## Connect Visual Studio Code to GitHub

1. Open Visual Studio Code.
2. Select the **Accounts** icon.
3. Select **Sign in with GitHub**.
4. Continue in your browser.
5. Authorize Visual Studio Code.
6. Return to Visual Studio Code after authentication succeeds.

---

## Create the GitHub Repository

1. Sign in to [GitHub](https://github.com/).
2. Select **New repository**.
3. Enter a repository name.
4. Add a short description.
5. Choose whether the repository should be public or private.
6. Create the repository.
7. Copy its HTTPS URL.

Example:

```text
https://github.com/your-username/your-project.git
```

---

## Open the Repository in Visual Studio Code

Open the Command Palette:

```text
Command + Shift + P
```

On Windows:

```text
Control + Shift + P
```

Search for:

```text
Git: Clone
```

Paste the repository URL and choose where to save it.

When prompted, open the cloned repository in Visual Studio Code.

---

## Create a React and TypeScript Project

Open the Visual Studio Code terminal and confirm that it is inside the project directory.

Run:

```bash
npm create vite@latest .
```

Select the following options:

- **Framework:** React
- **Variant:** TypeScript
- **Linter:** ESLint, when requested

If Vite reports that the current directory is not empty, select:

```text
Ignore files and continue
```

Only choose this option when the directory contains expected repository files, such as `README.md` or `.gitignore`.

---

## Install Project Dependencies

After Vite creates the project, run:

```bash
npm install
```

This installs the packages listed in `package.json`.

---

## Start the Development Server

Run:

```bash
npm run dev
```

The terminal will display a local address similar to:

```text
http://localhost:5173/
```

Open the address in your browser.

If port `5173` is already being used, Vite may select a different port, such as:

```text
http://localhost:5174/
```

Always open the exact URL shown in the terminal.

---

## Test the Initial Application

Confirm that:

- The local website loads
- The Vite starter page appears
- No major errors appear in the terminal
- Browser DevTools opens correctly
- The Console does not contain unexpected errors

Open Browser DevTools using:

```text
Command + Option + I
```

On Windows:

```text
Control + Shift + I
```

---

## Save the Initial Project to GitHub

Check the changed files:

```bash
git status
```

Add the project files:

```bash
git add .
```

Create the first commit:

```bash
git commit -m "Initialize React application"
```

Push the commit:

```bash
git push
```

Refresh the GitHub repository and confirm that the project files appear.

---

## Firebase Preparation

Sign in to the [Firebase Console](https://console.firebase.google.com/).

You do not need to create the complete Firebase setup before Day 2 unless instructed. Confirm only that:

- You can access Firebase
- You can create a project
- You are signed in with the correct Google account

---

## Vercel Preparation

Sign in to [Vercel](https://vercel.com/) using GitHub.

Confirm that:

- Your Vercel account is active
- Vercel is connected to GitHub
- You can see the option to import a Git repository

The application will be deployed during Day 3.

---

## AI Coding Assistant Preparation

Make sure you can access the AI coding assistant you intend to use.

Before the workshop, practice asking it to:

- Explain a code block
- Generate a small React component
- Identify an error
- Suggest a correction
- Explain how to test the correction

AI-generated code must still be reviewed, understood, and tested.

---

## Final Setup Checklist

Before attending the workshop, confirm that:

- [ ] A GitHub account has been created
- [ ] A Firebase account is accessible
- [ ] A Vercel account is connected to GitHub
- [ ] An AI coding assistant is accessible
- [ ] Visual Studio Code is installed
- [ ] Git is installed
- [ ] Node.js LTS is installed
- [ ] npm is available
- [ ] A modern web browser is installed
- [ ] Visual Studio Code is connected to GitHub
- [ ] A GitHub repository has been created
- [ ] The repository has been cloned
- [ ] A React and TypeScript project has been created
- [ ] Project dependencies have been installed
- [ ] The development server runs successfully
- [ ] The initial project has been pushed to GitHub

## Next Step

After completing the setup, continue to:

[Day 1 — Planning and Development](Day-1)