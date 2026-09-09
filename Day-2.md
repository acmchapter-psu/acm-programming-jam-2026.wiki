# Day 2 — Firebase and Debugging

## Objective

Day 2 introduces backend services, user authentication, persistent data, security rules, and structured debugging.

## Topics

- Firebase project creation
- Firebase web application registration
- Environment variables
- Firebase Authentication
- Cloud Firestore
- User-owned records
- Firestore security rules
- Browser DevTools
- Error investigation
- Testing authentication and database operations

## Firebase Workflow

1. Create a Firebase project.
2. Register the web application.
3. Copy the Firebase configuration.
4. Add the configuration to the local environment file.
5. Enable an authentication method.
6. Create the Cloud Firestore database.
7. Connect Firebase to the application.
8. Create data containing the authenticated user's ID.
9. Configure Firestore security rules.
10. Test create, read, update, and delete operations.

## Debugging Workflow

When something fails:

1. Reproduce the problem.
2. Read the visible error message.
3. Open Browser DevTools.
4. Check the Console.
5. Check failed Network requests.
6. Verify authentication state.
7. Verify Firebase configuration.
8. Inspect Firestore security rules.
9. Apply one focused correction.
10. Test the same action again.

## Security Reminder

Authentication confirms who the user is. Firestore security rules determine what the authenticated user is allowed to access.

A secure application should ensure that users can only access records they own unless the requirements explicitly allow otherwise.

## Participant Deliverable

Participants should finish Day 2 with:

- Working authentication
- Persistent Firestore data
- Records associated with user IDs
- Appropriate Firestore security rules
- Evidence of testing and debugging

## Workshop Content

[Open the complete Day 2 workshop](https://acmchapter-psu.github.io/acm-programming-jam-2026/workshop-day-02.html)

## Next Step

Continue to [Day 3 — Deployment and Optimization](Day-3).