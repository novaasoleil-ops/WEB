# Morrow Coffee House — Uganda café website

Premium, responsive coffee-house storefront concept for a single café in Kampala, Uganda. Includes a cinematic Three.js coffee-cup hero, customer ordering flow, a staff order dashboard and a stock-control screen.

## Customer pages
- `index.html` — cinematic homepage and featured drinks
- `menu.html` — menu and category filters, illustrative prices in UGX
- `order.html` — cart, quantities, customer details, pickup/delivery preference and demo payment choices
- `contact.html` — contact information and enquiry form

## Staff tools
- `admin.html` — order queue, status updates and daily demo sales summary
- `inventory.html` — sample ingredient stock, editable quantities, low-stock alerts and add-item form

## Run locally
Open `index.html` in a browser or use VS Code Live Server. Place a test order, then open `admin.html` in the same browser to see it in the staff queue. Inventory edits persist in that browser.

## Important demo limitations
Order and inventory data use browser localStorage: they are not shared across devices or staff members and can be cleared with browser data. Demo payments do not charge money or verify transactions. No real authentication, payment gateway, database, tax or delivery integration is configured. Connect a secure backend/database and staff login before operating this as a live business. Replace the illustrative menu/prices, exact Kampala address, phone, email, opening hours and WhatsApp number before launch. The order flow opens WhatsApp's share composer without a preconfigured business number. The contact form uses a demo email placeholder.

## Hosting
Connect the repository to Netlify and publish the repository root (`.`); no build command is required.
