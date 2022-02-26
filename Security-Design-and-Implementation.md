# Security

## Resources used for backend authentication

To implement security, two tutorials were used: https://www.bacancytechnology.com/blog/flask-jwt-authentication and 
https://www.bezkoder.com/react-hooks-jwt-auth/.  Since the two tutorials were written separately, the flask app was tested 
with postman and then the react tutorial was modified to match up with what the flask was expecting.  This took some work
to do.

## Security for Orders

Attributes: user.is_admin, user.can_manage_orders, user.home_office_code, status.office_code, order.office_code

1. Only FED-ADMIN and FED-HOSS can create and delete orders.   Implementation: If **can_manage_orders** = N (all users except FED-ADMIN, FED-HOSS, and FED-HOSS-ADMIN):
    - Add Order menu option: Hide
    - Delete button on Order detail screen: Hide  
    - Backend: Controller raises exception
2. FED-ADMIN can update all attributes and update status to any value.  FED-HOSS/FED-HOSS-ADMIN can update all attributes but can only update status to the *next status*<sup>see note below</sup>.  All other users can only update the status to the *next status*.
    - If **user.is_admin**=N, all fields are disabled on detail screen
    - If **office code** of user and *next status* match, Update Status button is displayed.
    - Backend: Controller for updating raises exception if **user.can_manage_order** = N.
3. FED-ADMIN can view all orders.  FED users have a choice of either viewing all orders or "active" orders.  An order is active for a FED user if **office code** of user and either the current or *next status* match.
   - If **user.is_admin**=N, UI will give option of viewing all orders or active orders
   - Backend: separate controllers for viewing all or active orders.  Records filtered based on rules.
4. State users can view either all orders where office code of user and the order match or "active orders".  An order is active for a FED user if office code of user and either the current or *next status* match.
   - If **user.is_admin=N**, UI will give option of viewing all orders or active orders
   - Backend: same controllers as backend but if state user, the controller for all orders will use a different query

## Security for Users
Attributes: user.is_admin, user.can_manage_users, user.home_office_code, user.performed_action

1. Only admins (user with -ADMIN) can create users.  FED-ADMIN can create a user for any office, other users can only create users associated with their home office code. 
   - If logged in **user.can_manage_users**=N, hide Users menu option (currently only have Create User option, which will be replaced with Users option)
   - If logged in **user.can_manage_users**=Y and **user.is_admin=Y**, provide LOV for **office code**, otherwise default **office code** to logged in **user.office code**
   - Backend: Raise exception if (1) logged in **user.can_manage_users**=N or (2) logged in **user.can_manager_users**=Y and office codes of admin user and created user do not match
2. FED-ADMIN can view all users.  Other admin users can view users with the same home office code.  All other users cannot view users.
   - Backend: 
     - Listing: 
       - If logged in **user.is_admin**=Y, retrieve all.  
       - If logged in **user.is_admin=N** and **can_manage_users**=Y, retrieve all users where office code of logged in user and retrieved user match
       - If logged in **user.can_manage_users**=N, raise exception
     - Retrieve specific user
       - If logged in **user.can_manage_users**=Y and office code of retrieved user and admin user do not match, raise exception
       - If logged in **user.can_manage_users**=N, raise exception
4. A logged in user can only update, inactivate, or update the password of a target user they can view
   - UI: Nothing to do since logged in user will not be able to access target users they can't view
   - Backend: Controllers will raise exception if user tries to update a user they can't view based on rules 1-3.
5. A user can delete any user they can view unless the target user has performed any database actions.
   - UI: If target user.performed_action=Y, disable Delete button.
   - Backend: Controller will raise exception if target user.performed_action=Y.  If user performs any action in db, user.performed_action is set to Y.

## User Privileges Functionality

### Fed Staff User
| User | Is Admin | Manage User | Manage Order|
|------|----------|-------------|-------------|
| FED-ADMIN | Y | Y | Y |
| FED-AOC | N | N | N |
| FED-HOSS | N | N | Y |
| FED-MAIL | N | N | N |
| FED-AOC-ADMIN | N | Y | N |
| FED-HOSS-ADMIN | N | Y | Y |
| FED-MAIL-ADMIN | N | Y | N |


### State Staff User

Below shows security for MA-02 and MA-02-ADMIN state staff, same concept would apply to all state staff. 
| User | Is Admin | Manage User | Manage Order|
|------|----------|-------------|-------------|
| MA-02 | N | N | N |
| MA-02-ADMIN | N | Y | N |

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
 