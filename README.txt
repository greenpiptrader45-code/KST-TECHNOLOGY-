KST MARKETPLACE — WEBSITE PACKAGE
=================================

FILES
- index.html: the complete storefront.
- products.js: the editable product catalogue.
- assets/shop-hero-products.png: the homepage shopping banner.

CURRENT FEATURES
- Responsive design for Android/mobile and desktop.
- Product categories, live search and sorting.
- Product detail pop-up.
- Shopping cart with quantity controls.
- WhatsApp order-request checkout.
- Contact links and product request link.

IMPORTANT BEFORE PUBLISHING
1. Open products.js and replace sample product names/descriptions with the real items you sell.
2. Add confirmed prices. Use a number for price in Naira, or null to show "Contact for price".
3. Add product photos to the assets folder and set image to e.g. "assets/iphone-15.jpg" on the matching product entry.
4. Confirm the WhatsApp number in index.html. Current number is +234 704 872 4126.
5. Confirm the contact email in index.html. Current email is kstsupport1@gmail.com.

HOW TO ADD A PRODUCT
Copy one object inside the array in products.js and change its id (use a new unique number), name, category, price, icon, description and optional image.
Example:
{id:13,name:"Bluetooth Speaker",category:"Audio",price:25000,tag:"New",icon:"🔊",description:"Portable Bluetooth speaker.",image:"assets/speaker.jpg"}

FREE HOSTING
Upload the contents of this folder to your GitHub Pages repository. Keep index.html, products.js and the assets folder together in the repository root. GitHub Pages can host this static site for free.

ORDER / PAYMENT LIMITATION
The current checkout sends an order request to WhatsApp. It does NOT collect card payments, verify bank transfers, calculate shipping automatically, manage stock across customers, or provide an admin dashboard. Those features need a secure backend or commerce/payment service. Do not treat a WhatsApp order request as a confirmed paid order.
