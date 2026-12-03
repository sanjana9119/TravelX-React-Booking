# TRAVELX React booking demo

## 1. Install prerequisites
- Install Node.js 18 or newer from https://nodejs.org/
- Install Visual Studio Code.

## 2. Open the project
- Extract `TravelX_React_Booking.zip`.
- In VS Code choose **File → Open Folder** and select `TravelX_React_Booking`.
- Open **Terminal → New Terminal**.

## 3. Install and run
```bash
npm install
npm run dev
```
Open the localhost address printed by Vite (normally http://localhost:5173).

## 4. Build
```bash
npm run build
npm run preview
```

## 5. How the project is organized
- `src/main.jsx`: React entry point.
- `src/App.jsx`: navigation, destination search, filters, booking forms, account demo, and booking list.
- `src/data.js`: editable destination, hotel, and package data.
- `src/styles.css`: responsive dark charcoal and gold design.
- `index.html`: browser page title and root element.

## 6. Booking flow
1. Select a travel date and number of guests in the search bar.
2. Choose a destination, hotel, or package.
3. Click the related booking button.
4. Enter name, email, and phone number.
5. Submit. A booking reference is created and the enquiry is stored in browser `localStorage`.
6. Select **Your bookings** in the footer to view saved enquiries.

## Important: demo versus real booking
This project has a working front-end booking enquiry flow and browser-local booking history. It does **not** check live hotel/flight inventory, create supplier reservations, process payments, send emails, or create secure user accounts. Those production features require a backend (for example Node.js + Express), database (MongoDB/PostgreSQL), authentication, payment provider, and hotel/flight API integrations. Never collect real payment details in this front-end demo.

## Customization
Edit arrays in `src/data.js` to change destinations, hotels, package names, prices, descriptions, and photos. Replace demo image URLs with images you have permission to use.
