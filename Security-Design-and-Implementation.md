# Security

## Resources used for backend authentication

To implement security, two tutorials were used: https://www.bacancytechnology.com/blog/flask-jwt-authentication and 
https://www.bezkoder.com/react-hooks-jwt-auth/.  Since the two tutorials were written separately, the flask app was tested 
with postman and then the react tutorial was modified to match up with what the flask was expecting.  This took some work
to do.

## Hiding Options

### UI

1. Only FED-ADMIN and FED-HOSS can create and delete orders.   Implementation: If can_create_update_delete_orders = N (all users except FED-ADMIN, FED-HOSS, and FED-HOSS-ADMIN):
    - Add Order menu option: Hide
    - Delete button on Order detail screen: Hide   b. All users can advance status if the office code of both the user and the next status[^1] match
    - Backend: Controller raises exception if user cannot create or delete order
2. FED-ADMIN can update all attributes and update status to any value.  FED-HOSS/FED-HOSS-ADMIN can update all attributes but can only update status to the next status[^big].  All other users can only update the status to the next status[^1].
    - If is_admin=N, all fields are disabled on detail screen
    - If office code of user and next status[^1] match, Update Status button is displayed.
    - Backend: Controller for updating raises exception if user cannot create or delete order
3. FED users have a choice of either viewing all orders or "active" orders.  An order is active for a FED user if office code of user and either the current or next status[^1] match.
4. State users can view either all orders where office code of user and the order match or "active orders".  An order is active for a FED user if office code of user and either the current or next status[^1] match.

[^big]: This is a FOotnote
   

   <br/>**Visibility**: FED-ADMIN can view all orders, all others can only view orders if either (1) office code of user and status match or (2) office code of user and next status match[^1]
   <br/>**Attribute:** 
   <br/>*.  Rule:* user.can_create_update_delete_orders 
   <br/>*. Visibility*: user.is_admin, user.home_office_code, status.office_code, status.sequence

    - Enter URL 
2. **Rule:** From update status screen, you can only update to the next status sequentially if the office code of the status and user's home office match. For exception to sequential rule, see 2a.
   <br/>**Attributes:** user.home_office_code, status.office_code
   <br/>**Implementation:** When user selects update status, only display Update Status button if user is allowed to update the status.
   <br>2a. Exception: If status is AOC-RECEIVED and user is FED-MAIL, AOC-FLOWN is skipped and next status is MAIL-RECEIVED.
3. **Rule:** If user cannot update status from update status screen, Update button should say View and when clicked, user should go to a view screen.   
4.  **Rule:** Only admins (user with -ADMIN) can add, create, update, or delete users.
   <br/>**Attributes:** user.user_admin 
   <br/>**Implementation:** If user_admin = N, disable Users menu option (previously Create Users) 
5. 

   <br/>**Attributes:** 
   <br/>**Implementation:**If can_change_own_password != Y (all users without -ADMIN)
  - Change Password menu option should be disabled (menu option not currently implemented)

   <br/>**Attributes:** 
   <br/>**Implementation:**If user_admin = Y and is_admin != Y and status code does not match ??

   <br/>**Attributes:** 
   <br/>**Implementation:**If can_create_update_delete_orders = Y and is_admin != Y and status code does not match ??

### Backend
Error if:
  - updating an order and can_create_update_delete_orders != Y 
  - adding order and an order and can_create_update_delete_orders != Y
  - del
  - Update should say View if next status is undefined or empty string (not truthy).  For calculating next status, work with Merrit
If user_admin != Y (all users without -ADMIN)
  - Users (previously Create Users) should be disabled
If can_change_own_password != Y (all users without -ADMIN)
  - Change Password menu option should be disabled (menu option not currently implemented)



## User Privileges Functionality

### Fed Staff User
| User | Order Privilege | User and Password Privilege |
|------|------------|------|
| FED-ADMIN | create/read/update/delete any order | Add users and change passwords |
| FED-AOC | | |
| FED-HOSS | create/read/update/delete any order | |
| FED-MAIL | | |
| FED-AOC-ADMIN | | Change password for FED-AOC and FED-AOC-ADMIN |
| FED-HOSS-ADMIN | | Change password for FED-AOC and FED-AOC-ADMIN |
| FED-MAIL-ADMIN | | Change password for FED-AOC and FED-AOC-ADMIN |

### State Staff User

Below shows security for MA-02 and MA-02-ADMIN state staff, same concept would apply to all state staff. 
- MA-02 can read and update all orders associated with their home office MA-02
- MA-02-ADMIN can create/read/update/delete all orders associated with their home office MA-02 and can change the passwords for both MA-02 and MA-02-ADMIN

### Update Status Screen (from Scan code)
- If the current status is a status directly before the first status for their status, the user can update to their first status
- If the current status is associated with their office, the staff can update to the next status and can revert to the previous status
- Exception to the previous rule: status cannot be reverted if it is the first status for that office
Note: These rules do not apply to the Update Orders screen which can be accessed from the Orders List

## User Security Options
Security is based on fields in users table:
- office_code - home office code.  Each office will have two accounts, one that can change passwords and one that can't.
For example, MA-01 and MA-01-ADMIN.  There will also be an account just called ADMIN with a home office of FED-ADMIN.
- can_create_update_delete_orders: Y or N.  If Y, the user can create
orders and update and delete any orders.  This priv would be 
given to FED-ADMIN, FED-HOSS, and FED-XX offices.

- can_update_status_for: ALL, <office_code>, or NONE.
  - ADMINs and FEDs get ALL
  - Others get:
    - NONE if the account is meant to be read-only
    - <office_code> if from a Congressional Office
 
- can_update_password_for: ALL, <office_code>, SELF, NONE
  - ALL would be given to ADMIN
  - <office_code> would be given to admin for an office (for instance, office code of MA-01-ADMIN would be MA-01) and 
  would allow that person to update their own password and the password for any user where office_code is MA-01.
  - SELF would be given to office if you want an account to be able to change their own password.  Recommend only letting 
  MA-01-ADMIN do that.
  - NONE Could be given to office account (MA-01): choose between SELF and NONE

## Population
Here are how sample accounts should be populated:

ADMIN

Username ADMIN
office_code FED-ADMIN
can_update_status_for ALL
can_update_password_for NONE or SELF
can_create_update_delete_orders Y
is_admin Y

Username FED-HOSS / FED-AOC
office_code FED-HOSS / AOC-HOSS
can_update_status_for ALL
can_update_password_for NONE or SELF
can_create_update_delete__orders Y
is_admin N

FED-HOSS-ADMIN / AOC-HOS-ADMIN - same as above (including office code) except can_update_password_for 
would be FOS-HOSS or FED-AOC which would allow the admin to update password for FED-HOSS or FED-AOC

NJ-02
office_code NJ-o2
can_update_status_for NJ-02
can_update_password_for NONE or SELF
can_create_update_delete__orders N
is_admin N

NJ-02-ADMIN - same as above (including office code) except can_update_password_for 
would be FOS-HOSS or FED-AOC which would allow the admin to update password for NJ-02


office_code FED-HOSS / AOC-HOSS
can_update_status_for ALL
can_update_password_for NONE or SELF
can_create_update_delete__orders Y
is_admin N
 