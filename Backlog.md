Below are some possible coding options.  Each item should have an issue unless noted otherwisee.

MVP
- Screen for printing QR code ("QR code" button on FE => screen that just shows QR code with option to print)
- Screen when scan QRCode (done?)
- Force change pw on first log in unless CHANGE_ON_FIRST_LOGIN is N
- Change password
- Restrict records retrieved for STATE staff

Other
- UI Security:
  - Route to login page if not logged in
  - Route to scan page when click on order if can_update_delete_orders is N
  - Hide User Admin from everybody except if user home office is FED-ADMIN 
  - Hide Create Order if can_update_delete_orders is N
- File structure (Terence/Ethan)
- UI (to discuss):
  - Add "Update" and "QR Code" buttons to FE
  - Condensed output that displays 20+ orders on the screen at one time
- User maintenance
  - List, Update Password
  - Create (done), Update, Delete user
- More tests
- Log table (Terence)
- Security on backend for updating status for STATE office staff
- Error handling: duplicate order

