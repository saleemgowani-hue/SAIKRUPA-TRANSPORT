SN VOICE LR  -  Bolkar Transport LR (Bilty) Bharein
SAIKRUPA TRANSPORT, Supa, Tal. Parner, Dist. Ahilyanagar
SN Softech Solutions

LAPTOP PAR CHALANE KE STEPS (Windows)
1. Python 3.10+ install karein (python.org) - "Add Python to PATH" zaroor tick karein.
2. Is ZIP ko extract karein.
3. run.bat par double-click karein.
   - Pehli baar internet chahiye (libraries install hongi, 2-5 minute).
   - Notepad khulega: .streamlit\secrets.toml mein GEMINI_API_KEY daalein, save karein.
4. Browser mein http://localhost:8501 khulega.

PHONE SE CHALANE KE LIYE (same WiFi)
- Laptop ka IP dekhein (cmd mein: ipconfig), phir phone Chrome mein  http://LAPTOP-IP:8501
- Dhyan: plain http par phone ka mic block ho sakta hai. Phone mic ke liye
  online (HTTPS) Streamlit Cloud version ya type karne wala box use karein.
- Windows Firewall puchhe to "Allow" karein.

KYA KAM KARTA HAI
- Mic/type -> AI se fields -> edit -> "Save + PDF" -> pink LR PDF (original format) -> saved list (CSV).
- Data lr.db file mein laptop par save hota hai. Backup ke liye is file ko copy karein.

INTERNET KAB CHAHIYE
- Setup ke waqt aur voice/AI (Gemini) ke liye. LR form, save, PDF aur list internet ke bina chalte hain,
  par bina internet ke "Form bharein" (AI) kaam nahi karega, form haath se bharna hoga.

STREAMLIT CLOUD PAR LE JANE KE LIYE
- app.py, requirements.txt GitHub par daalein, secrets Streamlit Cloud ke Settings > Secrets mein paste karein.
- Online par SQLite permanent nahi rehta, database Supabase/Postgres par shift karna hoga.

LR KE UPAR KI DETAILS / LOGO
- .streamlit\secrets.toml mein COMPANY_NAME, GSTIN, MOBILES, EMAIL, JURISDICTION badlein - ye PDF mein chhapti hain.
- Saikrupa Transport ka naam, address aur GSTIN (27APPPN7247E1ZH) pehle se bhare hain.
- Mobile, email, bank details, apna logo, signature aur mohar (stamp) Company Details tab se bharein / upload karein.
- PDF ka size A4 landscape se thoda lamba hai; print karte waqt "Fit to page" chunein.

UPDATE KAISE KAREIN
- Purane folder mein sirf app.py aur .streamlit\config.toml badlein.
- lr.db (saved LR + company details), .streamlit\secrets.toml aur logo.png ko mat chhedein.

LR WHITE HAI, logo upar-baayen, digital signature 'Signature of Booking Official' par. Freight type (TBB / To Pay / Paid) Weight ke Actual column ke sabse niche chhapta hai. Digital signature band karna ho to form mein checkbox hata dein.
UPDATE: app.py ke saath logo.png aur signature.png bhi copy karein.

MULTIPLE ITEMS
- Form mein Items ki lines hain (Packages / Packing / Description). "Item jodein" se max 8 lines.
- Voice mein bolein: "2 wooden box copper rod aur 5 bori chawal" to 2 line apne aap ban jaati hain.
- Update: app.py aur signature.png (aur logo.png) copy karein.

MOBILE ORDER: LR par numbers us order mein chhapte hain jis order mein Company Details tab mein likhe hain.

QR CODE: PDF ke neeche QR chhapta hai (LR ki details). "QR (PNG)" button se QR alag image ki tarah download/share kar sakte hain.
UPDATE: app.py, requirements.txt, signature.png copy karein.


QR CODE SE LR KHOLNA
--------------------
LR PDF mein jo QR hai, scan karne par wahi LR (poora format) phone mein khulta hai aur wahan se PDF download bhi hota hai.
Iske liye:
1. App online (Streamlit Cloud) par chal rahi ho aur "Public" ho.
2. Company Details > "App ka online link" mein app ka link daalein (jaise https://xxxx.streamlit.app) ya secrets.toml mein APP_URL.
3. secrets.toml mein QR_SECRET = "koi lamba gupt shabd" rakhein (link nakli banne se bachta hai). Ise baad mein badla to purane QR kaam nahi karenge.
Link khulne par sirf usi LR ki details dikhti hain.
Agar APP_URL khali hai to QR mein LR ka text hi aayega (laptop par offline chalate waqt).
Free Streamlit app kuch der use na ho to so jaati hai - pehli baar scan par 30-60 second lag sakte hain.
Naya package pymupdf requirements.txt mein joda gaya hai (LR ki photo dikhane ke liye).


LR SAVE AUR EDIT
----------------
- "Save + PDF" ek hi button: LR save bhi hota hai aur PDF bhi milti hai. "Save + Print" se save hokar print khulta hai. Bill mein bhi yahi do button hain.
- "Saved LR" page par sab LR dikhte hain, upar search box hai. LR chunkar "Edit karein" dabayein, form mein khul jaayega.
  Badlav karke PDF download karein, wahi LR update ho jaata hai aur naya PDF (WhatsApp par bhi) chala jaata hai.
- Online (Streamlit Cloud) par LR surakshit rakhne ke liye SUPABASE_SETUP.txt padhein.

DESKTOP SHORTCUT
- VoiceLR folder mein "Shortcut to Desktop.bat" par double-click karein. Desktop par "SN Voice LR" ka icon ban jaayega.
- Aage se software usi icon se kholein. (VoiceLR folder ko shortcut banane ke baad kahin aur na hatayein.)

BILL (GST INVOICE) - har LR ka ek bill
- Menu mein "🧾 Bill" chunein, ya LR form / Saved LR mein "🧾 Is LR ka Bill banayein" dabayein.
- Party ka address, GSTIN aur GST type ek baar bharne par yaad reh jaate hain - agli baar apne aap aate hain.
- GST: "GST (RCM 5%)" chunein to RCM 5% ki tax table chhapegi (total mein nahi judta). "Non GST" par tax ka kuch nahi chhapta. Party doosre state ki ho to IGST.

PRINT
- LR form, Saved LR aur Bill page par "🖨️ Print" button hai. Dabate hi print dialog khulta hai, printer chunkar Print karein.
- LR ka size A4 se thoda alag hai: print dialog mein "Fit to page / Fit to printable area" chunein.
- Mobile par PDF naye tab mein khulti hai, wahan Share > Print se print karein.

PARTY GSTIN
- LR form mein Consignor aur Consignee ke saath GSTIN ka box hai. Ek baar daal kar LR save karein - agli baar party ka naam likhte hi GSTIN apne aap aa jaayega.
- Bill banate waqt wahi GSTIN (aur usse State) apne aap bill mein aata hai.

LR REGISTER (Excel)
- Menu mein "📒 LR Register". Software mein bani LR apne aap aati hain; bahar bani LR form se jodein (Date, LR No, Consignor, Consignee, From, To, Truck).
- "Kab se / Kab tak" chunkar "📥 Excel Register download karein" - company naam, address, GSTIN ke saath professional Excel.

SAVED BILLS
- Menu mein "🗂️ Saved Bills": saare bane hue bill, Invoice No / Party / GSTIN / LR / Truck se dhoondhein, date se chhantein.
- Bill chunkar: kholein/badlein, PDF download, Bill print, LR print.

REPORTS (Day-wise / Month-wise)
- Menu mein "📊 Reports": Is mahina / Mahina chunein / Financial year / Apni dates.
- Screen par Kul LR, Freight, Advance, Balance; Excel mein 3 sheet - Day-wise, Month-wise, LR Details.

PARTIES (GSTIN + address ek baar)
- Menu mein "🏢 Parties": party ka naam, GSTIN, address aur bill ka GST type ek baar daalein.
- LR form mein naam likhte hi GSTIN, aur Bill mein naam/address/GSTIN apne aap aa jaata hai.

KAI LR KA EK BILL
- Bill page par pehli LR chunein, phir "➕ Is bill mein aur LR jodein" se baaki LR tick karein.
- Har LR ki alag line banti hai; amount jud kar total aata hai. Juda hua LR kisi aur bill mein nahi jaata.

A4 PRINT
- LR A4 aadi (landscape) aur Bill A4 khadi (portrait) page par, kinaron se thoda andar - print mein kuch nahi katega.

TALLY MEIN ENTRY (TallyPrime, sirf laptop/offline version)
1. Tally mein ek baar: F1 Help > Settings > Connectivity > "TallyPrime acts as" = Both, Port = 9000. Tally band-chalu karein.
2. Software mein "⚙️ Tally" page > "Tally se connect karke list laayein".
3. Company, Voucher type (GST SALE), Sales/Freight ledger aur stock item (GST / Non GST, FIXED / MT / KG) chunein > Save.
4. Bill page par "📤 Tally mein bhejein". Party ka ledger Tally mein na ho to GSTIN/address ke saath apne aap banta hai.
- Bhejte waqt Tally khula ho aur sahi company khuli ho.
- Ek bill ek hi baar jaata hai; dobara bhejna ho to "Haan, dobara bhejna hai" tick karna padta hai.
- Pehli baar kisi TEST company par 1-2 bill bhej kar Tally mein check kar lein.

RATE
- LR form mein "Rate Rs." aur "Rate kis par" (Per MT / Per KG / Fixed) chunein: Freight = Weight x Rate apne aap.
- Bill ki har line mein bhi Rate + unit; bill PDF mein Quantity ke paas Rate column (jaise 2,600.00/MT).
