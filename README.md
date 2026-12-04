# BOOMBY DOOR Restaurant Booking — Starter PWA

## Included
- Mobile-first customer reservation form
- Admin dashboard with pending/confirm/reject actions
- CSV export
- Installable PWA manifest and offline service worker
- Restaurant address, phone and map/WhatsApp links

## Demo limitations — read before using for real bookings
This is a front-end prototype. It stores requests in the current browser's localStorage only.
It does NOT send bookings to staff, synchronize devices, prevent double-booking, or provide secure admin authentication.
The demo PIN is `2468` and is visible in the front-end source. Do not use this PIN or prototype as a live production booking system.

## Run locally
Open `index.html` for a basic preview. For PWA install/offline support, serve the folder over HTTPS (or localhost).
For example, use any static hosting provider and upload all files in this folder.

## To launch for real customers
Connect a backend/database, secure admin login, server-side validation, table/slot capacity rules,
and WhatsApp/SMS/email notifications. Replace the demo admin PIN with proper authentication.

## Customization added
- Admin dashboard > Customize website
- Upload a restaurant logo and homepage background
- Add/edit a customer-facing event announcement with date/time and optional poster
- Change the demo admin PIN/password
- Changes persist in the same browser/device

Image uploads are limited to 1.8 MB each to reduce browser storage issues.
Customization and bookings remain local to that browser. For multi-device updates, secure login,
shared database, and live booking operations, deploy a backend.


## Expanded Admin Panel: Website & Events Settings
- Change restaurant display name and tagline from Admin > Website & Events Settings
- Upload/change restaurant logo and homepage hero background
- Edit homepage eyebrow, main heading and description
- Add multiple upcoming events (singer nights, New Year, live music, festivals, etc.)
- Each event supports title, performer/singer name, date, time, description and poster/photo
- Edit or delete saved events; upcoming events appear on the customer homepage
- Change the admin password/PIN

Events and branding are stored in this browser's local storage in this prototype. They do not sync to other phones or computers. A production launch needs a secure backend, shared database, server-side authentication, image storage and booking notifications. Demo PIN is 2468 until changed.


## Professional Contact & Location Customization
From Admin > Website & Events Settings, the owner can now edit:
- Restaurant contact/call number
- WhatsApp number, including country code
- Full restaurant address
- Google Maps directions link is regenerated automatically from the restaurant name and address
- Customer-facing Call and WhatsApp links update automatically

These settings are saved locally in this browser in the demo. They will sync across devices only after connecting a shared backend/database. The default admin PIN is 2468 unless changed.
