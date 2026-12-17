# Morrow Coffee House — premium café website

A responsive four-page coffee shop website concept with a cinematic Three.js coffee-cup hero and subtle motion throughout.

## Pages
- `index.html` — animated 3D homepage, featured drinks, visit information
- `menu.html` — coffee, iced drinks, tea, pastries and snacks with category filters
- `order.html` — interactive cart, quantities, subtotal and WhatsApp order-message handoff
- `contact.html` — café details and contact form

## Visual direction
Warm espresso browns, cream, muted caramel, editorial serif typography, slow transitions, floating 3D coffee cup and restrained motion. Responsive layouts for desktop and mobile, with reduced-motion support.

## Run locally
Open `index.html` in a browser or use a local static server (e.g. VS Code Live Server).

## Before launch
Replace sample café address, phone number, email, hours, menu items and prices with the real details. The menu and prices are sample RWF content. The order page opens a WhatsApp share link; add the café's international WhatsApp number in `assets/js/order.js` by changing `https://wa.me/?text=` to `https://wa.me/250XXXXXXXXX?text=`. The contact form uses a demo email address in `assets/js/main.js`. Images are remote Unsplash URLs. Three.js loads from jsDelivr and the hero should degrade gracefully if WebGL/CDN is unavailable.

## Netlify
Connect this repository to Netlify and publish the repository root. No build command is required; publish directory: `.`.
