# Keep Walking Shoes Shop: setup

Files: index.html, firebase-config.js, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, firestore.rules

## Update steps (do them in this order)
1. **Publish the new rules first.** Firebase Console > Firestore Database > Rules. Delete everything, paste the contents of `firestore.rules`, click **Publish**.
2. Upload all changed files to GitHub (index.html, firebase-config.js, sw.js, firestore.rules) and commit.
3. Wait 2 to 3 minutes, reload the site twice. The login screen should say **Version 7**.
4. Sign in as the owner (wanjohisteve85@gmail.com). The app creates your owner profile automatically.
5. Open **More > Add a team member** to create logins for staff.

## Roles
| | Cashier | Manager | Owner |
|---|---|---|---|
| Record sales, take debt payments | yes | yes | yes |
| See stock levels | yes | yes | yes |
| See profit, buying prices, expenses | no | yes | yes |
| Add stock, record expenses | no | yes | yes |
| Delete records | no | yes | yes |
| Excel backup | no | yes | yes |
| Add / switch off users, change roles | no | no | yes |

## Keeping records safe
- Every record shows who saved it. The top of the app shows **All saved**, **Syncing** or **Offline**.
- Deleting a record never erases it. It is hidden from the app but kept and listed in the Excel backup under **Deleted records**.
- **More > Download Excel backup** makes one .xlsx file (Sales, Payments, Customer balances, Stock levels, Stock purchases, Expenses, Deleted records). Do it weekly and keep the file in Google Drive or email it to yourself.
- A switched-off user can no longer read or save anything.

## Shoes and photos
- **Stock tab > Add a new shoe**: photo, name, selling price, buying price and pairs in stock. Photos are shrunk on the phone and saved inside the database, so no extra Firebase service is needed.
- Each shoe card shows pairs left, pairs sold, and a red **SOLD OUT** ribbon when none are left. Use **+ Stock** when new pairs arrive and **Edit** to change the price or photo.
- On the Sell tab, choosing a shoe fills in its price and shows its photo and pairs left.
- You must publish the updated `firestore.rules` (it adds the `shoes` collection) or saving shoes will fail.
