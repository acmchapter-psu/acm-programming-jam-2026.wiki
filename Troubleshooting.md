# Troubleshooting

Use this page when the development environment, Firebase connection, deployment, or custom domain does not work as expected.

## Before You Start

When investigating a problem:

1. Reproduce the problem.
2. Read the complete error message.
3. Identify the action that caused it.
4. Check the Visual Studio Code terminal.
5. Check the Browser DevTools Console.
6. Make one correction at a time.
7. Repeat the same test.

> Do not randomly change several files at once. If the problem disappears, you will not know which change fixed it.

---

## Visual Studio Code Problems

### The Terminal Is Not Visible

In Visual Studio Code, select:

```text
Terminal → New Terminal
```

Keyboard shortcut on macOS:

```text
Control + `
```

Keyboard shortcut on Windows:

```text
Control + `
```

---

### Visual Studio Code Opened the Wrong Folder

Check the folder name shown in the Explorer panel.

To open the correct project:

1. Select **File**.
2. Select **Open Folder**.
3. Choose the folder containing `package.json`.
4. Open a new terminal.

Confirm the current directory:

```bash
pwd
```

On Windows Command Prompt:

```cmd
cd
```

---

### Visual Studio Code Does Not Recognize Git

Run:

```bash
git --version
```

If the command is not recognized:

1. Install [Git](https://git-scm.com/downloads).
2. Close Visual Studio Code completely.
3. Reopen Visual Studio Code.
4. Run the command again.

---

## Node.js and npm Problems

### `node` or `npm` Is Not Recognized

Run:

```bash
node --version
npm --version
```

If either command fails:

1. Install the current Node.js LTS version from [nodejs.org](https://nodejs.org/).
2. Close and reopen Visual Studio Code.
3. Open a new terminal.
4. Run both commands again.

---

### `package.json` Cannot Be Found

Example error:

```text
npm error Could not read package.json
```

This normally means the terminal is in the wrong folder.

Locate the folder containing `package.json`, then move into it:

```bash
cd your-project-folder
```

Run:

```bash
npm install
```

---

### Project Dependencies Are Missing

Example errors:

```text
Cannot find module
```

```text
Module not found
```

Install the dependencies:

```bash
npm install
```

Then restart the development server:

```bash
npm run dev
```

---

### A Package Is Missing

If the error names a specific package, install it.

For example:

```bash
npm install firebase
```

Then restart the development server:

```bash
npm run dev
```

---

### Dependency Installation Fails

Try:

```bash
npm install
```

Read the first meaningful error shown in the terminal.

Also confirm that:

- The internet connection is working
- Node.js is installed
- The terminal is inside the correct project
- `package.json` exists

Avoid deleting files until you understand the error.

---

## Vite Problems

### The Current Directory Is Not Empty

When running:

```bash
npm create vite@latest .
```

Vite may display:

```text
Current directory is not empty
```

If the directory only contains expected repository files such as `README.md` or `.gitignore`, select:

```text
Ignore files and continue
```

Do not continue if the directory contains another application or important files that may conflict with the new project.

---

### The Development Server Does Not Start

First install the dependencies:

```bash
npm install
```

Then run:

```bash
npm run dev
```

If it still fails, read the first error shown in the terminal.

---

### Port 5173 Is Already in Use

Vite may display:

```text
Port 5173 is in use, trying another one
```

This is not necessarily an error. Vite will provide another URL, such as:

```text
http://localhost:5174/
```

Open the exact URL displayed in the terminal.

To stop an older development server, open its terminal and press:

```text
Control + C
```

---

### Environment Variable Changes Do Not Appear

Vite reads environment variables when the server starts.

After changing `.env`:

1. Save the file.
2. Stop the development server:

```text
Control + C
```

3. Restart it:

```bash
npm run dev
```

Vite environment variables must begin with:

```text
VITE_
```

Example:

```env
VITE_FIREBASE_PROJECT_ID=your-project-id
```

---

### The Page Is Blank

Open Browser DevTools and check the **Console**.

Common causes include:

- An incorrect import
- A JavaScript runtime error
- A missing component
- An incorrect file path
- A missing environment variable
- A component returning invalid content

Correct the first meaningful error, save the file, and refresh the page.

---

## Git and GitHub Problems

### Git Does Not Know Your Identity

Example error:

```text
Author identity unknown
```

Configure your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Then try committing again.

---

### Files Are Not Appearing on GitHub

Check the repository status:

```bash
git status
```

Add the files:

```bash
git add .
```

Commit them:

```bash
git commit -m "Describe the changes"
```

Push the commit:

```bash
git push
```

Refresh the repository page on GitHub.

---

### `git push` Is Rejected

The remote repository may contain changes that are not available locally.

Check the status:

```bash
git status
```

Then retrieve and integrate remote changes:

```bash
git pull --rebase
```

Push again:

```bash
git push
```

If Git reports a conflict, resolve the conflicting files before continuing.

---

### A Secret or `.env` File Appears on GitHub

Do not place private credentials in the repository.

Add `.env` to `.gitignore`:

```gitignore
.env
.env.*
```

If it was already committed, adding it to `.gitignore` will not remove its history. Revoke or replace any exposed private credential.

> Firebase web configuration values are not a replacement for security. Authentication and Firestore security rules must still protect the application.

---

### GitHub Actions Deployment Failed

Open:

```text
GitHub Repository → Actions
```

Select the failed workflow and inspect the failed step.

Common causes include:

- Build errors
- Missing dependencies
- Incorrect deployment configuration
- Missing environment variables
- Incorrect repository permissions
- Incorrect Node.js version

Test the production build locally:

```bash
npm run build
```

Correct local build errors before redeploying.

---

## Browser DevTools

### How to Open DevTools

On macOS:

```text
Command + Option + I
```

On Windows:

```text
Control + Shift + I
```

You can also right-click the page and select **Inspect**.

---

### Where to Find Application Errors

Open the **Console** tab.

Look for:

- Red error messages
- Firebase error codes
- Permission errors
- Failed imports
- Undefined values
- Network failures

Copy the complete error message when asking for help.

---

### Where to Find Failed Requests

Open the **Network** tab and repeat the action that failed.

Look for red requests, then inspect:

- Request URL
- Status code
- Response
- Error message
- Request payload

---

### The Console Appears Empty

Confirm that:

- The correct browser tab is open
- The correct Console level is enabled
- No search filter is hiding messages
- The problem was reproduced after opening DevTools

Clear the Console and repeat the failed action.

---

## Firebase Configuration Problems

### Firebase Is Not Connected

Confirm that:

- Firebase is installed
- The configuration file exists
- The application imports the Firebase configuration
- The `.env` file exists in the project root
- Every required variable begins with `VITE_`
- The development server was restarted

Install Firebase if necessary:

```bash
npm install firebase
```

---

### The Application Uses the Wrong Firebase Project

Open:

```text
Firebase Console → Project Settings → General
```

Compare the Firebase web configuration with the values in `.env`.

Example:

```env
VITE_FIREBASE_API_KEY=your-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
VITE_FIREBASE_APP_ID=your-app-id
```

Make sure all values belong to the same Firebase project.

---

### Quotes or Extra Characters Break the Configuration

Avoid unnecessary unmatched quotation marks.

Incorrect:

```env
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com"
```

Correct:

```env
VITE_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
```

Also check for:

- Extra spaces
- Typing mistakes
- Incorrect project IDs
- Missing values
- Duplicate variables

---

## Firebase Authentication Problems

### Account Creation Does Not Work

Open:

```text
Firebase Console → Authentication → Sign-in method
```

Confirm that the authentication provider used by the application is enabled.

For email and password authentication, enable:

```text
Email/Password
```

Also check the Browser Console for a Firebase authentication error code.

---

### Anonymous Authentication Does Not Work

Open:

```text
Firebase Console → Authentication → Sign-in method
```

Enable:

```text
Anonymous
```

Refresh the application and test again.

---

### The User Is Signed In but the Application Does Not Update

Authentication state may still be loading.

Confirm that the application listens for authentication changes using Firebase's authentication state observer.

Also check:

- Browser Console errors
- Whether the correct Firebase project is being used
- Whether the signed-in user appears under Firebase Authentication
- Whether the page was refreshed after configuration changes

---

### The Deployed Domain Is Not Authorized

Open:

```text
Firebase Console → Authentication → Settings → Authorized domains
```

Add the production domain if required.

Examples:

```text
your-project.vercel.app
```

```text
your-custom-domain.com
```

Do not include:

```text
https://
```

Do not include a path after the domain.

---

## Cloud Firestore Problems

### Firestore Is Empty

An empty Firestore database means no successful document write has occurred.

Check that:

- The user is signed in
- The application is connected to the correct Firebase project
- The create function is actually called
- The Browser Console does not report an error
- The Firestore rules allow the write
- You are viewing the correct collection

Repeat the create action while DevTools is open.

---

### “Missing or Insufficient Permissions”

This message means Firestore security rules rejected the operation.

Check that:

- The user is authenticated
- The security rules were published
- The collection path matches the application
- The document contains the required ownership field
- The ownership field matches the authenticated user's UID

Example ownership field:

```javascript
ownerId: user.uid
```

Example rule:

```javascript
allow create: if request.auth != null
  && request.resource.data.ownerId == request.auth.uid;
```

---

### Firestore Rules Were Edited but Nothing Changed

After editing the rules, click:

```text
Publish
```

Wait briefly, then repeat the same operation.

Also confirm that the application and the Firestore Rules page belong to the same Firebase project.

---

### Signed In, but Firestore Blocked the Request

Authentication and authorization are different:

- Authentication confirms the user's identity.
- Firestore rules determine what that user can access.

Check whether the document contains the exact ownership field expected by the security rules.

For example, these fields do not match:

```text
ownerId
```

```text
ownerID
```

Firestore field names are case-sensitive.

---

### Data Disappears After Refreshing

The application may be storing data only in React state or browser memory.

To make the data persistent:

1. Save the document to Cloud Firestore.
2. Read the documents from Firestore when the application loads.
3. Display the returned Firestore data.

---

### Users Can Read Another User’s Records

Review the security rules immediately.

A read rule for private user records should verify ownership:

```javascript
allow read: if request.auth != null
  && resource.data.ownerId == request.auth.uid;
```

The application query should also request only the authenticated user's records.

Security must be enforced by Firestore rules, not only by frontend filtering.

---

## Vercel Deployment Problems

### Vercel Deployment Failed

Open:

```text
Vercel → Project → Deployments
```

Select the failed deployment and inspect the build logs.

Common causes include:

- `npm run build` fails
- A package is missing
- Environment variables are missing
- TypeScript reports an error
- A filename has incorrect capitalization
- The deployment uses an outdated commit

Test locally:

```bash
npm run build
```

---

### Environment Variables Are Missing in Vercel

Open:

```text
Vercel → Project → Settings → Environment Variables
```

Add each variable using exactly the same name used by the application.

For Vite, the names must begin with:

```text
VITE_
```

After adding or changing variables, redeploy the application.

---

### The Vercel Website Uses Old Code

Check that:

- The newest commit was pushed to GitHub
- Vercel deployed the correct branch
- The deployment completed successfully
- The production domain points to the newest deployment

You can manually redeploy from the Vercel Deployments page.

---

### The Application Works Locally but Not on Vercel

Compare the two environments.

Check:

- Vercel environment variables
- Build logs
- Firebase authorized domains
- Case-sensitive file paths
- Production API configuration
- Browser Console errors on the deployed website

---

## GitHub Pages Problems

### The Page Is Blank After Deployment

A Vite project deployed to GitHub Pages may need the correct base path.

Example:

```typescript
export default defineConfig({
  base: "/repository-name/",
  plugins: [react()],
});
```

If a custom domain is used, `/` may be appropriate instead.

After changing the configuration:

```bash
npm run build
```

Commit and push the change.

---

### Refreshing a Route Produces a 404 Error

GitHub Pages serves static files and does not automatically understand client-side routes.

Possible solutions include:

- Use hash-based routing
- Add a suitable `404.html` fallback
- Configure the application as a single-page application
- Use Vercel when simpler SPA routing is preferred

---

### GitHub Pages Custom Domain Does Not Work

Open:

```text
GitHub Repository → Settings → Pages
```

Confirm that the custom domain is saved.

Then check the required DNS records in Cloudflare.

Do not use the same hostname for both GitHub Pages and Vercel.

---

## Cloudflare and Custom Domain Problems

### The Custom Domain Shows “Invalid Configuration”

Check that:

- The DNS record type is correct
- The record name is correct
- The target matches the hosting provider
- Conflicting DNS records were removed
- The Cloudflare proxy status matches the provider's instructions
- The same hostname is not pointed to multiple hosts

---

### The Domain Is Connected to the Wrong Host

Choose one host for the hostname:

- Vercel, or
- GitHub Pages

For example, do not configure:

```text
university-portal.example.com → Vercel
```

and also:

```text
university-portal.example.com → GitHub Pages
```

Use separate subdomains if both deployments must remain available.

---

### DNS Changes Are Not Visible Yet

DNS updates can take time to propagate.

Confirm that the record was saved, then wait and use the hosting platform's refresh or verification button.

Avoid repeatedly replacing correct records while propagation is still occurring.

---

### HTTPS Is Not Available

HTTPS certificates are normally issued after DNS verification succeeds.

Check that:

- The DNS configuration is valid
- The domain points to the correct host
- There are no conflicting records
- The hosting platform recognizes the domain

Certificate issuance may take additional time after the DNS check succeeds.

---

## Images and Assets

### An Image Does Not Appear

Check:

- The file exists
- The path is correct
- The filename matches exactly
- Capitalization matches
- The file was committed and pushed
- The extension is correct

Incorrect:

```text
18-firestore-task-document-owner-id.png.png
```

Correct:

```text
18-firestore-task-document-owner-id.png
```

---

### The Image Works Locally but Not After Deployment

Linux deployment environments use case-sensitive filenames.

These may be treated as different files:

```text
Image.png
```

```text
image.png
```

Make the HTML path and actual filename identical.

---

## Embedded Video Problems

### A YouTube Video Does Not Appear

Use the embed URL:

```html
https://www.youtube.com/embed/VIDEO_ID
```

Do not use the normal watch URL inside the iframe.

Correct example:

```html
<iframe
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Workshop demonstration video"
  allowfullscreen>
</iframe>
```

Set the video's visibility to:

```text
Unlisted
```

Do not set it to **Private** if participants need to watch it without individual authorization.

---

### A Google Drive Video Does Not Play

Confirm that the sharing setting is:

```text
Anyone with the link — Viewer
```

For an embedded video, use:

```html
https://drive.google.com/file/d/FILE_ID/preview
```

Some browsers may require third-party cookies for Google Drive playback.

For workshop videos, an unlisted YouTube video generally provides more reliable embedded playback.

---

## Asking for Help

When requesting help, provide:

- What you were trying to do
- What you expected to happen
- What actually happened
- The complete error message
- A screenshot of the error
- The Browser Console output
- The relevant file or code section
- The steps needed to reproduce the problem

Avoid sending only:

```text
It does not work
```

A clear error report makes the problem easier and faster to solve.

## Related Pages

- [Software Setup](Software-Setup)
- [Day 1 — Planning and Development](Day-1)
- [Day 2 — Firebase and Debugging](Day-2)
- [Day 3 — Deployment and Optimization](Day-3)
- [Frequently Asked Questions](FAQ)