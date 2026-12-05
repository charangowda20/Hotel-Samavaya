# Hotel-Samavaya
Digital QR Menu System: A lightweight, digital QR menu application for Hotel to scan a table QR code, browse menu items with price and dietary indicators,manage their cart, and submit orders directly via WhatsApp with automatic table identification.


🌟 Key Features:

📱 Mobile-First Design: Responsive, touch-friendly UI optimized for smartphones.

🏷️ Automated Table Parsing: Extracts the table number dynamically from URL query parameters (e.g., ?table=5 or ?t=12).

🛒 Interactive Cart System: Add, increment, decrement, and view cart totals dynamically without page reloads.

💬 WhatsApp Order Dispatch: Constructs a cleanly formatted WhatsApp message detailing ordered items, quantities, sub-totals, table number, and total bill amount.

🔍 Fast Search & Filter: Instant search bar and category pills (Main Course, Breads, Starters, Beverages) to quickly locate dishes.

🌱 Veg / Non-Veg Badges: Visual indicators standard across digital dining menus.

⚙️ Dynamic Configuration: In-app setup modal to update the table number manually or set the destination WhatsApp business number

🚀 Live Demo & Usage
1. URL Query Parameters
When generating QR codes for dining tables, attach the table number parameter to your hosted URL: https://your-domain.com/index.html?table=4

2. Whatsapp message format:

   When a customer clicks "Order on Whatsapp" , the app launches Whatsapp with a pre-populated messages:
   *NEW ORDER - HOTEL SAMAVAYA*
📍 *Table Number:* 4
-------------------------
• Paneer Butter Masala x 2 = ₹480
• Garlic Butter Naan x 3 = ₹135
-------------------------
💰 *Total Amount:* ₹615

Please confirm our order!

3. 🛠️ Tech Stack
HTML5: Semantic structure.
CSS3: Custom styles, CSS variables, and modern flexbox layouts.
JavaScript (Vanilla ES6+): Dynamic rendering, cart management, search filtering, and URL parsing.
Typography: Plus Jakarta Sans via Google Fonts.
