# StoneFire Pizza Story — Website

## Folder structure
- `index.html` — homepage
- `about.html` — brand story and dough process
- `menu.html` — pizza menu, crust selection, cart and WhatsApp order enquiry
- `gallery.html` — image gallery with lightbox
- `contact.html` — two locations, phone, maps and opening hours
- `css/style.css` — responsive visual system
- `js/app.js` — menu data, cart, GST, WhatsApp order composer, navigation and gallery

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. For best local testing, use VS Code Live Server or run `python -m http.server 8000` from this folder and visit `http://localhost:8000`.

## Deployment
Upload the contents of this folder to a static host such as Netlify, Vercel static hosting, GitHub Pages or your web host. Keep the folder paths unchanged.

## Integrations and launch checklist
- WhatsApp order enquiry: uses the publicly listed business phone `+91 80000 24604`. It opens a pre-filled WhatsApp message; it does not submit or confirm an order.
- Maps: Google Maps search/embed links are used for the two listed locations.
- Reservations: not represented as confirmed online bookings. Connect a real booking provider or backend before offering booking confirmation.
- Payments / live orders / counter screen: require a secure backend, database and payment-provider integration. This static front-end does not process payments or sync orders to a counter.
- Replace the gallery and hero stock photographs with the restaurant's own approved photos before publishing.
- Confirm outlet-specific hours, menu prices and crust price differences with the business before launch.
- Add official logo files and verified social-media links when supplied.
- Add privacy policy / terms pages if collecting customer information or launching checkout.

## Menu notes
- The detailed pizza list uses the 14 pizza names and base prices supplied by the business owner in the prior brief.
- 6% GST is calculated on the cart subtotal.
- No price difference between crust choices was supplied, so the same listed menu price is used for both. Confirm this before going live.
- Other categories appear as navigation labels only; no unverified item prices or product listings are invented.
- Image references are remote Unsplash image URLs and require internet access.
