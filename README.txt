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
Tracking repair
Tracking now resolves the private customerOrderCodes mapping and listens directly to the order, with history fallback. Same anonymous browser session required. Old orders from another UID cannot be recovered by four digits alone. Existing rules unchanged. Test on live Firebase before production.
Table-wise tracking update
Tracking and My Orders display only orders belonging to the scanned table. Direct code lookup also checks the table. Existing per-table saved codes are retained. Order IDs remain unique per anonymous account, not per table. Firestore rules are unchanged. Test on one phone: order at table 1, scan table 5 (no table 1 orders), try table 1 code at table 5 (no match), order at table 5, return to table 1 and verify its own history. Browser session must remain intact. Live Firebase testing is required.
Bill completion and tracking closure
Deploy the new Firestore rules together with the HTML. Successful EmailJS submission (including automatic email on Served) closes tracking. For printing, staff must confirm successful printing after the print dialog; browsers cannot verify physical printing. Closing removes customerUid from the order and archives it as archivedCustomerUid, revoking customer access while retaining staff reports. The 4-digit reservation remains reserved. Previously emailed orders are hidden in the customer UI; historical orders need staff reprint/confirmation or email to revoke database access. Previously printed orders cannot be identified automatically. Test on Firebase before production. A successful email API response does not guarantee inbox delivery. If closing fails after printing or sending, retry bill printing and confirm closure. Closing tracking is not payment confirmation.
