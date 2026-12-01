# Gate Log

Visitor lookup and in/out log for the entrance and exit gates. Works on a phone.

- The page is served by GitHub Pages. It holds no visitor data.
- Visitor list and log live in Firebase (Firestore), behind a sign-in.
- Only the emails listed in `firestore.rules` can read or write. Add people in
  Firebase → Authentication → Users, then add their email to the rules and publish.
