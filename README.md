# Expiry return to distributor register format: free Excel, Hindi + English

Expiry maal distributor ko wapas karna hai? Har batch ki ek row bharein. Sheet khud batati hai ki batch ka last sellable day kaunsa hai aur kitne din bache hain.

Saath mein supplier ke liye ek alag slip hai, jise aap bharkar print karte hain. Signup ya email nahi chahiye.

**Download:** [expiry_return_worksheet_hi_en.xlsx](https://github.com/NesayoHQ/pharmacy-expiry-return-worksheet/raw/main/expiry_return_worksheet_hi_en.xlsx)

Formulas LibreOffice Calc mein check kiye gaye hain. Microsoft Excel aur Google Sheets mein test nahi kiya gaya. [Test ki details](TESTED.md)

![Sample return list: invented medicines with batch number, expiry month and year, last sellable day, days left and bucket](preview-sample.png)

*Sample sheet, 13 December 2026 ko kholi gayi. Medicines, batches aur suppliers invented hain, kisi real shop ka data nahi.*

## Register mein kaunse columns hain

**Yeh aap bharte hain:**

| Column | Kahan se | Example (invented) |
|---|---|---|
| Medicine, batch no. | Pack se | SAMPLE medicine 07, SAMPLE-B07 |
| Expiry month and year | Pack se | 12 and 2026 |
| Qty on hand, pack | Shelf par ginkar | 6, 10s |
| Supplier, purchase invoice no. | Purchase bill se | SAMPLE supplier A, SAMPLE-INV-106 |
| Return-by date | Supplier se poochkar | Jo date supplier bataye |
| Action | Sheet ki list se chunkar | Return to supplier |
| Date sent, credit note no. | Maal bhejne ke baad | Pehle khali rahega |

**Yeh sheet khud nikaalti hai:**

| Column | Upar wale example ke liye |
|---|---|
| Last sellable day | 31 December 2026 |
| Days left | 18 (13 December 2026 ko) |
| Bucket | 0-30 days |

## Kaise bharein

1. **Return list - Blank** kholein. Isme 150 rows hain. Ek medicine ke do batch hain to do rows banayein.
2. Expiry month aur year numbers mein bharein. Pack par EXP 08/2026 hai to 8 aur 2026 likhein. Sheet 31 August 2026 dikhayegi, 1 August nahi.
3. Supplier se return-by date poochkar bharein. Har supplier ki terms alag ho sakti hain, isliye sheet yeh date khud nahi bharti.
4. Jo batches wapas jaane hain, unhe **Supplier slip - print** mein likhein aur print karein. Yeh slip list se apne aap nahi bharti. Isme 20 rows hain, aur supplier ki receipt ke sign ki jagah hai.
5. Credit note aaye to uska number list mein likh lein.

**Shelf par dhyan rakhein:** expired batches ko bechne wale stock se alag rakhein. Baaki stock mein jiski expiry pehle hai, use pehle bechein (FEFO). Nayi delivery ki expiry purane stock se pehle bhi ho sakti hai.

## Month ka last day kyun

Drugs Rules, 1945, Rule 96, Explanation: "the date of expiry shall be in terms of month and year and it shall mean that the drug is recommended till the last day of the month."

## Kya check kiya gaya

13 December 2026 ko Team Nesayo ne formulas ko LibreOffice Calc mein check kiya: 25 test rows, sab expected result se match hui. Inputs, results aur limits [TESTED.md](TESTED.md) mein hain.

## Galti mili?

Koi column kam hai, ya aapke Excel mein kuch alag dikhta hai? [Yahan likhein](https://github.com/NesayoHQ/pharmacy-expiry-return-worksheet/issues/new?title=Expiry%20return%20worksheet%3A%20correction&body=Spreadsheet%20app%20and%20version%3A%0AWhat%20I%20typed%3A%0AWhat%20the%20sheet%20showed%3A%0AWhat%20I%20expected%3A%0A%0APlease%20do%20not%20post%20patient%2C%20supplier%20or%20shop%20details%20here.) (GitHub account chahiye) ya hello@nesayo.com par email karein. Patient, supplier ya shop ki details na bhejein.

## Licence and maker

MIT. This is a template, not legal advice.

Made by Team Nesayo. We also make [billing software for medical stores](https://nesayo.com/v/free-pharmacy-billing-software?utm_source=github&utm_medium=readme&utm_campaign=expiry_return_worksheet&utm_content=return-register-readme&src=github), where billing is free forever. This sheet works without it.
