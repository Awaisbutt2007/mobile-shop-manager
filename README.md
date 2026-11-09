# Mobile Shop Manager

Mobile shop ka poora hisaab ek app mein: kaunsa mobile kis se kitne ka liya, kis ko kitne ka becha, kitna munafa hua, kis ne kitne dene hain aur humne kis ko dene hain.

## Kaise chalayein

**Laptop par:** `index.html` par double-click karein. Chrome ya Edge mein khul jayegi. Internet ki zaroorat nahi.

**Mobile par (app ki tarah install):**
1. Ye folder Vercel / Netlify par deploy karein (sirf static files hain, koi build nahi).
2. Mobile ke Chrome mein link kholein, phir menu se **"Add to Home Screen"** dabayein.
3. Ab ye app ki tarah khulegi aur offline bhi chalegi.

> Desktop setup (version 3): data laptop ki disk par file mein save hota hai (koi hadd nahi) aur har roz khud backup banta hai. Mobile / browser par data usi browser mein rehta hai. Laptop aur mobile ka data alag alag rahega. Ek device se doosre par le jane ke liye **Settings > Backup Download** karein, phir doosre device par **Restore** karein.

## Features

| Section | Kya karta hai |
|---|---|
| **Dashboard** | Aaj ki sale, aaj ka munafa, is mahine ka net munafa, galla (cash), stock ki value, lena/dena, 7 din ka chart |
| **Khareedo (Purchase)** | Brand, model, storage, RAM, rang, IMEI 1/2, condition, PTA, battery health, dabba/charger, seller ka naam/phone/CNIC, qeemat, kitne diye (baqi khud khata mein) |
| **Stock** | IMEI/model se search, In Stock / Sold / Wapas filter, har mobile kitne din se para hai (30+ din laal) |
| **Becho (Sale)** | IMEI se dhoondo, customer, qeemat, kitne liye (baqi udhaar khata mein), payment method, warranty, live munafa |
| **Receipt** | Print receipt (IMEI, warranty, terms) + WhatsApp par receipt bhejna |
| **Khata** | Har dealer/customer ka lena-dena, running balance, Paisa Mila / Paisa Diya, WhatsApp reminder, print |
| **Accessories** | Charger, cover, glass waghera ka stock, khareed, bikri, munafa, kam stock alert |
| **Repairing** | Job card, kharabi, charges, parts lagat, advance, status, WhatsApp "tayyar hai" message |
| **Kharche** | Kiraya, bijli, salary, chai waghera, category-wise |
| **Reports** | Aaj / kal / 7 din / mahina / pichla mahina / saal / custom: bikri, lagat, munafa, kharche, net munafa, brand-wise, CSV export, print |
| **Search 🔍** | IMEI, naam, phone, CNIC, invoice number, sab jagah ek saath |
| **Settings** | Dukan ka naam/pata/phone, shuru ka cash, default warranty, receipt terms, PIN lock, backup/restore |

## Hisaab kaise lagta hai

- **Munafa (mobile)** = becha - khareeda
- **Net munafa** = mobile + accessories + repair ka munafa - kharche
- **Galla** = shuru ka cash + jo paisa aaya - jo paisa gaya
- **Khata:** udhaar par becha to customer ki taraf *Lena*; dealer ko poore paise nahi diye to *Dena*. "Paisa Mila / Diya" se balance barabar hota hai.
- Mobile seller ko **wapas** kiya to jo paisa diya tha woh khata mein *Lena* ban jata hai.

## Files

- `index.html`: poori app
- `manifest.json`, `sw.js`, `icon.svg`: mobile par install aur offline ke liye

## Login / Account

- App khulte hi **Login page** aata hai. **Username** aur account key (MS1-...) daal kar **Login** — sirf pehli dafa, phir app seedha khulti hai (PIN laga ho to PIN mangti hai).
- **Create new account** dabane par popup: WhatsApp **0302-0942751** par apna username bhejein, wahan se account key milti hai. Key `D:\Web apps\Mobile Management\Mobile Shop Licence Tool` se banti hai.
- **Open demo account**: sample data ke saath app dekh sakte hain. Demo data sirf memory mein hota hai — kuch save nahi hota, asal data ko haath nahi lagta. "Exit demo" se wapas login page.
- Koi trial nahi, aur "Load demo data" button hata diya gaya hai.

## Doosre PC par install karna (Setup file)

`MobileShopSetup.exe` kisi ko bhi WhatsApp / USB / Google Drive se bhejein:
1. File par double-click karein → "Yes" dabayein.
2. App install ho jati hai, Desktop aur Start Menu par **Mobile Shop** icon ban jata hai, aur app apni window mein khul jati hai.
3. Aage se Desktop wale icon se kholein. Internet ki zaroorat nahi.

- Windows "Windows protected your PC" dikhaye to **More info → Run anyway** dabayein (file signed nahi, is liye ye warning aati hai).
- Admin password nahi chahiye. App `%LOCALAPPDATA%\Programs\MobileShop` mein install hoti hai, data `%LOCALAPPDATA%\MobileShopData` mein.
- Naya version: nayi setup file chala dein. Data mehfooz rehta hai.
- Hatana ho: Settings → Apps → "Mobile Shop Manager" → Uninstall.
- Windows 10/11 par Microsoft Edge (pehle se hota hai) ke zariye chalti hai.

## Version 3.0 — kya naya hai

**Data ki hifazat**
- Data ab `%LOCALAPPDATA%\MobileShopStore\shop-data.json` mein save hota hai — browser ki ~11,000 entries wali hadd khatam.
- **Auto backup:** har save par `Documents\MobileShop Backups` mein dated copy (90 din tak). Settings mein **extra folder** (USB / Google Drive / D: drive) do to wahan bhi copy jati hai — laptop kharab ho to data bacha rehta hai.
- Settings > "Restore from automatic backup" se kisi bhi din ka data wapas.
- App sirf **ek window** mein kaam karti hai; doosri window khule to "Already open in another window" aata hai — ek window doosri ka data nahi mita sakti.
- Purane version ka data pehli dafa kholne par khud naye system mein aa jata hai.

**Scanner / IMEI**
- Scanner ka Enter form submit nahi karta, cursor agle box par jata hai (Ctrl+Enter = save).
- IMEI 15 digit hona zaroori; space/dash khud hat jate hain; IMEI 1 aur 2 dono ka duplicate check — stock mein mojood IMEI dobara save **nahi** hota.
- Bika hua IMEI dobara khareedo to warning.
- Sale mein IMEI scan karo → phone bill mein aa jata hai aur target price khud bhar jati hai. Stock mein na ho to kuch add nahi hota.

**Sale / Purchase / Repair**
- Ek bill mein kai phones + accessories, discount, sale edit.
- Ek purchase bill mein kai phones ("Add another phone").
- Rs 0 qeemat par confirmation.
- Repair mein part accessory stock se minus hota hai; job cancel par advance cash book se wapas.
- Ek phone number = ek customer.
- Inventory / Accessories mein **Bulk price change** (Rs ya %, cost + margin, rounding).

**Security**
- Owner PIN + salesman ke alag login. Salesman delete/cancel/edit, munafa, reports, settings nahi dekh sakta.
- PIN encrypted (hash) save hota hai; **recovery code** se bhoola hua PIN reset.
- **Activity Log**: kis ne kab kya kiya.
- **Account**: koi trial nahi; Username + account key ke baghair app nahi khulti (sirf demo account). Keys `D:\Web apps\Mobile Management\Mobile Shop Licence Tool` se banti hain (woh folder kisi ko na dein).
- Laptop ki date ghalat ho to warning.

## Setup dobara banana
`builduild.cmd` chalayein → naya `MobileShopSetup.exe` ban jata hai (Windows ka apna C# compiler, kuch install nahi karna).
