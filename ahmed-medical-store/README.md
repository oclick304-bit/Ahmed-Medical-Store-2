# Ahmed Medical Store — Pharmacy Inventory, Billing & Udhar Ledger

## Kaise chalayein
1. Zip unzip karein, `index.html` browser mein kholein (Chrome / Edge / Safari).
2. Pehli baar **Sign Up** — pehla account hamesha **Owner** hota hai. Baad ke staff Manager / Cashier / Pharmacist ke taur par sign up karte hain, ya Owner **Staff & Roles** se add karta hai.
3. App khali shuru hoti hai (koi dummy data nahi).

## Roles
| Role | Kya kar sakta hai |
|---|---|
| Owner | Sab kuch: Reports, Staff & Roles, Settings, backup / reset |
| Manager | Dashboard, Inventory, Billing, Scanner, Udhar, Sales, Purchases (Reports / Settings nahi) |
| Cashier | Billing, Scanner (Product Sale), Sales dekhna, Udhar / payments |
| Pharmacist | Inventory, Expiry & Stock Alerts, Purchases, Scanner (Product Purchase / stock check) |
Jo section role mein nahi hota wahan lock aur dost-numa notice aata hai.

## Scanner receipt
Scan > **Product Sale** se receipt shuru hoti hai. **Scan next item** se barabar items add hote hain (dobara scan = quantity +1, stock tak). **Complete Order** par stock ghatta hai, sale aaj ki aur Date-Wise Sales mein jati hai, aur receipt aati hai jis par **Print** button hai.

## Folder
`index.html`, `css/style.css`, `js/app.js`, `assets/`, `manifest.webmanifest`, `sw.js`

## Zaroori
- Data isi browser mein save hota hai (accounts alag). Settings > Backup data zaroor karein.
- Camera ke liye HTTPS ya localhost chahiye. Password sirf is device ka lock hai.
