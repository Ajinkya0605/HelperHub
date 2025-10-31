## HelperHub

A full-stack mobile app for connecting users with service providers (helpers). The project consists of:

- `helper_hub`: React Native app (Expo + expo-router)
- `Helper_Hub_Back`: Node.js/Express backend (MongoDB)

### Prerequisites

- Node.js 18+
- npm or yarn
- Expo CLI (`npm i -g expo`)
- MongoDB database (Atlas or local)

### Project Structure

- `helper_hub/` — mobile app source
- `Helper_Hub_Back/` — backend API

### Backend Setup (`Helper_Hub_Back`)

1. Install dependencies
   - `cd Helper_Hub_Back`
   - `npm install`

2. Create `.env` in `Helper_Hub_Back/` with:
   - `PORT=3000`
   - `DB_URL=<your_mongodb_connection_string>`
   - `EMAIL_USER=<gmail_address_for_sending_emails>`
   - `EMAIL_PASS=<gmail_app_password>`
   - `IMAGEKIT_PUBLIC_KEY=<imagekit_public_key>`
   - `IMAGEKIT_PRIVATE_KEY=<imagekit_private_key>`
   - `IMAGEKIT_URL_ENDPOINT=<imagekit_url_endpoint>`

3. Start the server
   - `npm start`
   - Server listens on `PORT` (default suggested: `3000`). Routes are mounted at:
     - `/u` — user routes
     - `/h` — helper routes
     - `/otp` — OTP routes
     - `/appointments` — appointment routes
     - `/notification` — notification routes

Notes:
- Email sending uses Gmail via `nodemailer` and requires an app password.
- Image uploads use ImageKit (configure keys above).

### Mobile App Setup (`helper_hub`)

1. Install dependencies
   - `cd helper_hub`
   - `npm install` (or `yarn`)

2. Configure backend URL
   - Update `src/config/env.js` to point to your backend:
     - `export const url = 'http://<your-ip-or-host>:<port>'`
     - For local development on a device/emulator, use your machine's LAN IP and the backend `PORT` (e.g., `http://192.168.1.10:3000`).

3. Start the app
   - `npm run start` (or `yarn start`)
   - Use Expo Go (iOS/Android) or launch iOS/Android emulators via:
     - `npm run ios`
     - `npm run android`

### Common Scripts

- Backend: `cd Helper_Hub_Back && npm start`
- App (Expo): `cd helper_hub && npm run start`
  - iOS: `npm run ios`
  - Android: `npm run android`
  - Web: `npm run web`

### Environment and Security

- Do not commit `.env` files or secrets.
- The mobile app currently uses a hardcoded API URL in `src/config/env.js`; ensure it matches your backend.
- JWT secret in `Helper_Hub_Back/services/authentication.js` is hardcoded. For production, move to an env var and rotate regularly.

### Tech Stack

- Mobile: React Native, Expo, React Navigation, expo-router
- Backend: Node.js, Express, Mongoose, Nodemailer, ImageKit
- DB: MongoDB

### Troubleshooting

- Mobile app cannot reach backend:
  - Ensure phone/emulator can access your machine's LAN IP.
  - Confirm `PORT` is open and backend is running.
  - Update `src/config/env.js` to correct URL.

- Email sending fails:
  - Verify `EMAIL_USER` and `EMAIL_PASS` (Gmail app password) in backend `.env`.

- Image upload issues:
  - Check ImageKit keys and URL endpoint in backend `.env`.

### License

This project is provided as-is with no specified license. Add one if needed.


