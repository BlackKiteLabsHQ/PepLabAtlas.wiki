# Troubleshooting

## Firebase setup screen appears

Check that `.env.local` exists, the required `VITE_FIREBASE_*` values are populated, and you rebuilt after changing them. Required values include API key, Auth domain, project ID, and app ID.

## Google sign-in reports an unauthorised domain

Add the exact hostname (including the correct `www` or hosting subdomain) under Firebase Authentication → Settings → Authorized domains. Google sign-in requires HTTPS in production.

## Firestore permission denied

Confirm the app points to the intended Firebase project and database, and that the repository's current `firestore.rules` have been deployed. Do not make the database public to bypass a rules error.

## Firebase connects but user data does not appear

Check the browser console for the Firebase error code and verify that the signed-in account has accepted the app's current consent requirements.

## Page loads without styling or scripts

Confirm `index.html` and the `assets/` directory are directly inside the host document root. Avoid deploying the `dist/` directory as an unintended nested folder.

## An older version remains visible

Clear the browser cache/site data and unregister or refresh the service worker for the domain, then reload. Close installed app windows before retesting.

## Account deletion reports a partial failure

The client-side deletion sequence is not atomic across Firestore and Firebase Authentication. If Firestore deletion succeeds but Authentication deletion fails, follow the app's retry instructions and verify both systems independently. Do not infer full deletion from a success toast or disappearance of the profile alone. See [[Privacy and Account Management]].

For the full repository troubleshooting and security notes, consult the README on the `main` branch.
