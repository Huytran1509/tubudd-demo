# Tubudd demo

A student concept for Tubudd (RMIT Work Integrated Learning project, December 2026). It is not an official Tubudd product.

| Page | Link |
|---|---|
| Tubudd website concept | https://huytran1509.github.io/tubudd-demo/ |
| Tubudd app | https://huytran1509.github.io/tubudd-demo/app/ |
| Hanoi Food Map | https://huytran1509.github.io/tubudd-demo/foodmap/ |
| Partner console (hotel, employer, clinic) | https://huytran1509.github.io/tubudd-demo/partners/ |
| Buddy app (requests, Academy, answer checks, paid hours) | https://huytran1509.github.io/tubudd-demo/buddy/ |

## How the demo works

- Everything runs in the browser. There is no server, so what a visitor types stays on their own device.
- Buddy replies, buddy profiles, answers and proof cards are sample content written for the concept.
- Photos of the traveller couple and the buddies are AI-generated.
- Features that call Claude inside the original prototype, such as Menu Lens in the Food Map, do not work here.
- The team portal is not part of this site.

## Live features on a phone

These work on the website (they need https and your permission), not inside the Claude preview:

- **Scan** (camera button next to the search bar): point the camera at a menu or price list and each price gets a fair, a-bit-high or too-high mark from the Fair Price Index. The text is read on the phone with Tesseract.js and the photo is not uploaded. QR codes are read live too: VietQR bank codes (bank, account, amount), Wi-Fi codes, web links (with the e-visa site check) and Tubudd host or friend codes.
- **Location**: the Hanoi Food Map finds you when it opens, shows a blue dot and measures walking times from you; the doctor card sorts hospitals by distance; any buddy chat can send your location as a Google Maps link.
- **Read aloud** for phrase cards, the address card and the doctor card, using the phone's own Vietnamese voice.
- **Share** and **calendar files** (.ics) for the fast-track pass, meetings, the hospital visit and the e-visa reminder.

Third-party code served from `app/ocr/`: Tesseract.js and tesseract.js-core (Apache-2.0), the Vietnamese model from tessdata via @tesseract.js-data (Apache-2.0), and jsQR (Apache-2.0). Licence files are in that folder.

## Use it as a phone app

Scan the QR code or open https://huytran1509.github.io/tubudd-demo/app/ on a phone.

- iPhone: open the link in Safari, tap Share, then "Add to Home Screen".
- Android: open the link in Chrome and tap "Install" in the bar at the bottom, or choose "Install app" in the browser menu.

The installed app opens full screen and holds the Tubudd app and the Hanoi Food Map. Pictures you have seen stay available offline.

![QR code for the Tubudd app](tubudd-app-qr-card.png)
