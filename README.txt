FUZION SALOON - STARTER WEBSITE

Files:
- index.html: salon admin app + customer-only bill page
- firestore.rules: Firestore security rules
- firebase-config.js: public Firebase web config used by customers opening bill links

IMPORTANT SECURITY DESIGN
- The website has no visible login screen. Each owner browser silently signs in using Firebase Anonymous Authentication.
- Owner access is granted only when Firestore has admins/{anonymous UID} with active=true.
- Customer bill links are long random document IDs. Firestore allows a public get of a bill only when publicLink=true; customers cannot list bills or read services/customers/admins.
- Do not use open read/write rules. Do not reuse the Sateeja project. Create a separate Firebase project for Fuzion.

SETUP
1. Create a Firebase project named e.g. fuzion-saloon-pos.
2. Add a Web App and copy apiKey, authDomain, projectId, appId.
3. Authentication > Sign-in method > enable Anonymous.
4. Firestore Database > Create database.
5. Firestore Rules: paste firestore.rules and Publish.
6. Open firebase-config.js and replace the four PASTE... values with your Firebase Web App config. Keep this file beside index.html.
7. Deploy all four files (index.html, firebase-config.js, firestore.rules, README.txt) on GitHub Pages (or any static HTTPS host).
8. Open the site > Setup > paste the same Firebase config > Save config & connect.
9. The Setup page displays this browser's anonymous Device ID. In Firestore Data, create collection `admins`, create a document whose document ID is exactly that UID, and add field `active` (boolean) = true.
10. Reload the website. The dashboard is now enabled. Repeat step 8 for every owner device that should access the admin panel.
11. Add services under Services. Then create bills.

BILL LINKS
Each bill has a random long ID and is shared using WhatsApp's share URL. The customer opens a read-only bill page; the customer does not see the admin interface. Payment history updates on that same link after owner records later payments.

NOTES
- The public customer bill page loads Firebase settings from firebase-config.js, so this file must be deployed with index.html. The site is a starter build; test with sample bills before live use.
- Use the same published site URL for bill links. If the URL changes, previously sent links may need redirecting.
- Keep the Firebase config public web-app config only; never put service-account keys in this folder.
