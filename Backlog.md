## MVP for Proof of Concept
- Screen for printing QR code ("QR code" button on FE => screen that just shows QR code with option to print) (Merritt)
- Screen when scan QRCode (done?)
- Restrict records retrieved for STATE staff (Rajinder)
- Write up security/UI rules for updating status and adding office code (Ethan)
- Main flow:
  - Create order
  - Print QR code and attach to a flag box
  - Scan QR code through all phases, logging in as different users 

## MVP for Release
- Force change pw on first log in unless env var CHANGE_ON_FIRST_LOGIN in backend is N (Terence)
- Change password by user (Terence)
- Admin: Change password of user (Rajinder)
- Admin: Documentation on changing admin password from backend in case it is lost (Ethan)

## Implementation
  - Identify how orders are entered
  - Hosting plan
  - Support plan
  - Data backup/recovery plan
  - Training / rollout plan
  - Review and approval from Flag committee of above

## Other
- UI Security (Aaron)
  - Display user name on the screen
  - Route to login page if not logged in
  - Route to scan page when click on order if can_update_delete_orders is N
  - Hide User Admin from everybody except if user home office is FED-ADMIN 
  - Hide Create Order if can_update_delete_orders is N
- Update bugs, synchronize (Ethan)
- Backend: File structure (Terence/Ethan)
- UI (to discuss):
  - Add "Update" and "QR Code" buttons to FE
  - Condensed output that displays 20+ orders on the screen at one time
- UI/Backend: User maintenance (Ethan?)
  - List, Update Password
  - Create (done), Update, Delete user
- UI: Applying styles (Aaron)
- More tests
- Backend: Log table (Terence)
- Backend: Security on backend for updating status for STATE office staff
- UI?: Error handling: duplicate order
- Development Guide: Configuring Local Appp to Use Heroku (section temporarily removed because it contained heroku pwd information, section to be rewritten to hide sensitive information?) (Ethan)
