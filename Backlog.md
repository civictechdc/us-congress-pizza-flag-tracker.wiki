## MVP for Proof of Concept
- Restrict records retrieved for STATE staff (Rajinder)
- Write up security/UI rules for updating status and adding office code (Ethan) (find link from Ethan on slack)
- Main flow:
  - [x] Create order
  - [x] Print QR code and attach to a flag box with printout
  - [ ] Manual test: "Scan" QR code, or "scan" button, through all phases, logging in as different users
- Take off ominous component "Remove All" from order list. (PR 68)
- Create users for US state congressional offices (e.g. MD-01) to match already created admins for them (e.g. MD-01-ADMIN)

## MVP for Release
- On Scan page: Guard rails so you don't accidentally advance the order's status past another office's status.
- [x] Change password by user (Terence)
- [x] Admin: Change password of user (Rajinder)
- [ ] Force change pw on first log in unless env var CHANGE_ON_FIRST_LOGIN in backend is N (Terence)
    - That is, when congressional user signs in for the first time, prompt them to set a password.
- [ ] Admin: Documentation on changing admin password from backend in case it is lost (Ethan)

## MVP for Implementation
  - Identify how orders are entered
  - Hosting plan
  - Support plan
  - Data backup/recovery plan
  - Training / rollout plan
  - Review and approval from Flag committee of above

## Other
- **UI:** Security (Aaron)
  - [x] Display user name on the screen
  - [x] Route to login page if not logged in
  - [ ] Redirect user to "scan" page when the user clicks on order, if permission `can_update_delete_orders` is N (clarify)
    - Or hide the edit and make sure the route redirects you if you try to go there.
  - [ ] Hide User Administration page from everybody *except* if user home office is `FED-ADMIN`
      - [ ] Create admin page, or get the route from Ethan? 
  - Hide Create Order if `can_update_delete_orders` is N
- **UI** (to discuss):
  - Add "Update" and "QR Code" buttons to FE
  - Condensed output that displays 20+ orders on the screen at one time
- **UI**/Backend: User maintenance (Ethan?)
  - users menu option to replace add users (only -ADMIN can access this page)
    - click to get List of Users (see all users for their office)
      - click on user -> Edit User Info
        - Edit User screen -> change password or edit any field, delete
  - backend needs to implement listUser and updateUser endpoints/routes (Terrance)
- **UI**: Applying styles (Aaron)
- **UI**?: Error handling: duplicate order
- **UI**: if someone fails to log on, they get "Request failed with status code 401" regardless of whether they got their password or the user name wrong.

- [x] **Backend**: File structure (Terence/Ethan)
- **Backend**: Log table (Terence)
- **Backend**: Security on the backend for updating status for STATE office staff

- **Development Guide**: Configuring Local App to Use Heroku (section temporarily removed because it contained Heroku pwd information, section to be rewritten to hide sensitive information?) (Ethan)

- Update bugs, synchronize (Ethan)
- More tests
- update React Router (optional)



