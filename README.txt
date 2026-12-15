# THE CHAP HOUSE | Restaurant Management System

Firebase-powered restaurant dashboard with QR ordering, staff accounts, kitchen display, 80 mm KOT and billing, EmailJS and sales reporting.

## Files
- `Chap_House_Sales_Percentage.html`: application; rename to `index.html` for hosting.
- `firestore.rules`: restrictive Cloud Firestore rules for the existing application.

## Setup
1. Back up your existing HTML and Firestore rules.
2. In Firebase Console select your existing project. Enable Authentication > Email/Password and create a Firestore database.
3. Create the first administrator in Authentication. Copy the UID and manually create `users/{UID}` in Firestore with `name` (string), `email` (string), `role` (string: `admin`), and `active` (boolean: true). Never allow public admin registration.
4. Check the `firebaseConfig` in the HTML against Project Settings > Your apps. Keep existing configuration if correct.
5. Open Firestore Database > Rules, paste `firestore.rules`, test in the emulator or rules simulator, then Publish. These are Firestore rules, not Realtime Database or Storage rules.
6. Host index.html on HTTPS (Firebase Hosting or GitHub Pages). Add the hosting domain in Firebase Authentication authorized domains where needed.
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
- QR customer: public menu reads and validated pending order creation only. Private order reads are blocked; the existing QR screen falls back to asking the waiter for status. Secure live tracking requires authenticated ownership or a separate sanitized tracking backend.
- All staff order queries currently read the full orders collection. Floor staff UI filtering is not a security boundary; staff can read customer details. True per-staff isolation requires changes to queries and data model. Staff directory reads are allowed for floor roles to support assignment dropdowns.
- Only integer table numbers 1–50 are accepted. Disabled accounts must have `active: false`; legacy profiles missing active must be updated.
- Orders cannot be deleted by client applications. Removing a staff profile does not delete its Firebase Authentication account.

## Security limitations and production checklist
The current browser-only application submits prices, quantities and totals from the client. Rules constrain document shape, roles and state transitions, but cannot reliably validate every arbitrary item in a list or recompute the invoice. A malicious customer can submit incorrect totals or spam pending orders. Before accepting a QR order, verify prices and quantities against the menu. For production, move order creation, price validation, discount calculation and email sending to trusted Cloud Functions; deny direct public order writes once migrated. Add rate limits and App Check where supported. Use separate public menu and sanitized tracking data if required. Do not treat these rules as a complete production security audit.

## Test before publishing
Use Firebase Emulator Suite or Rules Playground: unauthenticated menu read allowed; private order/user reads denied; valid QR pending create allowed; QR accepted create and updates denied; inactive staff denied; role escalation denied; waiter bill edit denied; chef valid status transition allowed; order deletion denied. Test real QR order, KOT, bill email, report totals and CSV with test data. These rules have not been executed against a live Firebase project or compiled in an emulator in this session.
