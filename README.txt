THE CHAP HOUSE — QR Ordering
Setup
Firebase Console > Authentication > Sign-in method: enable Anonymous. Keep Email/Password enabled for staff.
Publish firestore.rules in Firestore Database > Rules. Test before production.
Deploy public/index.html (Vercel: use public as output directory; Firebase: firebase deploy --only hosting,firestore:rules --project the-chap-house).
Keep existing Firebase staff profiles and EmailJS configuration.
Customer flow
Scan table QR, select items, enter a valid billing email, place order. No Google login. The browser automatically obtains an anonymous Firebase session. Track using the four-digit code or My Orders in the same browser. Clearing site data or changing browser loses access. Codes are reserved atomically per anonymous account (9000 possible codes); different customers can share a code. A collision requires retry. Existing Google orders are not migrated.
Testing
Test missing email, successful order, waiter acceptance, kitchen status, refresh, tracking privacy in a second browser, and bill email delivery. Email delivery requires valid EmailJS configuration. Browser-calculated prices are not authoritative; production requires server-side validation and abuse controls. Staff access remains as in existing rules.
