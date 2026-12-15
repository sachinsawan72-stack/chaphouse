# THE CHAP HOUSE | Restaurant Management System

Firebase-powered restaurant dashboard with QR ordering, staff accounts, kitchen display, 80 mm KOT and billing, EmailJS and sales reporting.

## Files
- `public/index.html`: application; rename to `index.html` for hosting.
- `firestore-live-tracking.rules`: restrictive Cloud Firestore rules for the existing application.

## Setup
1. Back up your existing HTML and Firestore rules.
2. In Firebase Console select your existing project. Enable Authentication > Email/Password and Google (select a project support email) and create a Firestore database.
3. Create the first administrator in Authentication. Copy the UID and manually create `users/{UID}` in Firestore with `name` (string), `email` (string), `role` (string: `admin`), and `active` (boolean: true). Never allow public admin registration.
4. Check the `firebaseConfig` in the HTML against Project Settings > Your apps. Keep existing configuration if correct.
5. Open Firestore Database > Rules, paste `firestore-live-tracking.rules`, test in the emulator or rules simulator, then Publish. These are Firestore rules, not Realtime Database or Storage rules.
6. Host index.html on HTTPS (Firebase Hosting or GitHub Pages). Add the hosting domain in Firebase Authentication > Settings > Authorized domains. Google sign-in requires an authorized domain.
7. Configure EmailJS public key, service ID and template ID in the HTML. Restrict allowed origins and configure the template; never put private keys in HTML.
8. Sign in as admin, add menu items, generate tables and QR codes using the public HTTPS URL.

## Reports
Open Reports > Item-wise sales. Select dates and accepted/served status. Search items, filter category, sort and export CSV or print/save PDF. Sales % = item net sales / total net item sales for the selected period × 100. Qty % = item quantity / total quantity × 100. Discounts are allocated proportionally; item net sales exclude GST and service charge. Reports also include day-wise, bill-wise, discount, GST and service charge. Accepted orders are not proof of payment. Review tax settings with your accountant.

## Permissions and compatibility
- Admin: staff administration (except other admins), menu, tables, reports and billing.
- Manager: menu, tables, reports, billing and non-manager staff administration.
- Captain/Waiter: create and accept orders, reject pending orders, mark ready orders served. Bill edits are restricted to admin/manager/cashier; the existing UI may still show bill buttons to floor staff.
- Cashier: order operations and billing.
- Chef: read orders and advance Accepted > Preparing > Ready.
- QR customer: public menu reads; verified Google sign-in is required for pending order creation. Customers can read only orders whose customerUid matches their authenticated UID. Customers cannot update or delete orders.
- All staff order queries currently read the full orders collection. Floor staff UI filtering is not a security boundary; staff can read customer details. True per-staff isolation requires changes to queries and data model. Staff directory reads are allowed for floor roles to support assignment dropdowns.
- Only integer table numbers 1–50 are accepted. Disabled accounts must have `active: false`; legacy profiles missing active must be updated.
- Orders cannot be deleted by client applications. Removing a staff profile does not delete its Firebase Authentication account.

## Security limitations and production checklist
The current browser-only application submits prices, quantities and totals from the client. Rules constrain document shape, roles and state transitions, but cannot reliably validate every arbitrary item in a list or recompute the invoice. A malicious customer can submit incorrect totals or spam pending orders. Before accepting a QR order, verify prices and quantities against the menu. For production, move order creation, price validation, discount calculation and email sending to trusted Cloud Functions; deny direct customer order writes once migrated. Add rate limits and App Check where supported. Use separate public menu and sanitized tracking data if required. Do not treat these rules as a complete production security audit.

## Test before publishing
Use Firebase Emulator Suite or Rules Playground: unauthenticated menu read allowed; unauthenticated order/user reads and order creation denied; verified Google customer pending create allowed; own-order query allowed; other customers’ orders denied; QR accepted create and updates denied; inactive staff denied; role escalation denied; waiter bill edit denied; chef valid status transition allowed; order deletion denied. Test real QR order, KOT, bill email, report totals and CSV with test data. These rules have not been executed against a live Firebase project or compiled in an emulator in this session.

## Customer QR ordering and live tracking
1. Scan a table QR code using a phone (URL must contain `?table=12`, for example).
2. Tap Continue with Google and choose an account. Email is filled automatically and is read-only; the website cannot silently read accounts on a phone.
3. Wait for Live tracking connected, choose items and place the order.
4. The screen displays the four-digit order code and matching order details. Tap My Orders to see all orders for the signed-in account, or enter the four-digit code and tap Track Order.
5. Staff accept the order, kitchen advances Preparing and Ready, and floor staff mark Served. The customer sees changes through a Firestore snapshot listener. Rejected orders are also displayed.
6. Bill emailed appears when the order contains a billEmailedAt timestamp. Email delivery requires a working EmailJS configuration; this marker is not proof of inbox delivery.

## Tracking troubleshooting
- Access denied: publish the matching live-tracking rules to the same Firebase project used by the HTML.
- No matching orders: use the same Google account and correct four-digit code. Legacy orders without customerUid are not automatically linked.
- Offline or syncing: check internet access and tap Refresh tracking. Order placement requires a live connection.
- Google login error: enable Google provider and authorize the exact hosting domain; allow pop-ups or use the redirect fallback.
- The ownership query uses `where("customerUid", "==", uid)` and sorts locally. Do not grant public order reads to fix tracking.
- Four-digit codes are allocated from 1000–9999 using the current customer's loaded orders. They are not globally unique; concurrent orders can collide. Use a server-side transactional allocator for guaranteed uniqueness.

## Live tracking acceptance tests
Test with two different Google accounts and a staff account. Confirm that each customer sees only their own orders, including after reload, and that every staff status change appears on the phone. Test wrong codes, rejected orders, offline recovery, bill email, and report exports. No live Firebase or emulator verification was performed for this documentation.

## Firebase CLI deployment

Use this folder layout (only public/ is uploaded to Hosting):

```text
THE-CHAP-HOUSE/
  firebase.json
  firestore-live-tracking.rules
  README.md
  public/
    index.html
```

Rename public/index.html to index.html and place it inside public/. Keep rules and documentation outside public/. Install Node.js and run these commands in the project folder:

```powershell
npm install -g firebase-tools
firebase login
firebase deploy --only hosting --project the-chap-house
```

After testing the rules, deploy them separately:

```powershell
firebase deploy --only firestore:rules --project the-chap-house
```

The existing customer query uses a single customerUid equality filter, so no custom composite index configuration is required for that query. Google authentication and EmailJS must still be configured separately. If using GitHub Pages, firebase.json is not required for website hosting, but can still be used to deploy Firestore rules. Do not run firebase init over these files without a backup.

## Browser shortcut protection
Normal right-click, selection and copying remain available. Developer-tool shortcut blocking is a deterrent only; browser menus and other methods can still expose client code. Keep sensitive logic on the server.


## Editable billing email
Google login remains required for private tracking. Checkout prefills the Google email, but customers can edit the billing address. Deploy the updated rules together with HTML. The alternate billing email is not ownership verification; order access remains tied to customerUid. Live email delivery and rules require testing.


## Order placement fix
Order submission no longer requires a live tracking snapshot. Google sign-in and a successful Firestore write remain required. Tracking retries after a confirmed write. Existing rules are unchanged. Four-digit IDs are not guaranteed unique across concurrent sessions. Test with a real customer account before production use.
