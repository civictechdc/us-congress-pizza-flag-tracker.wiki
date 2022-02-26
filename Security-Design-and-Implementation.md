# Calculating Next Legitimate Status
- Next potential status is used to calculate next legitimate status.  
- By default, next potential status of an order is the status that is the status that proceeds the order status on the status list.  For the FED-MAIL account, if an order has a status of AOC_RECEIVED then the optional AOC_FLOWN is ignored and the next status is MAIL_RECEIVED.  If there is no next status on the status list, then the next potential status is blank.
- If the office code of the next potential status and the current user match, the legitimate status is set to the potential status, otherwise there is no legitimate status.

# Security for Orders

Attributes: user.is_admin, user.can_manage_orders, user.home_office_code, status.office_code, order.office_code

1. Only FED-ADMIN and FED-HOSS can create and delete orders.   Implementation: If **can_manage_orders** = N (all users except FED-ADMIN, FED-HOSS, and FED-HOSS-ADMIN):
    - Add Order menu option: Hide
    - Delete button on Order detail screen: Hide  
    - Backend: Controller raises exception
2. FED-ADMIN can update all attributes and update status to any value.  FED-HOSS/FED-HOSS-ADMIN can update all attributes but can only update status to the next legitimate status.  All other users can only update the status to the next status.
    - If **user.is_admin**=N, all fields are disabled on detail screen
    - If **office code** of user and next legitimate status match, Update Status button is displayed.
    - If **office code** of user and current order match, Revert Status is enabled (see exception below if status is COMPLETED), otherwise Revert Status is disabled.
    - If status is COMPLETED and office code of user and current order match and order was updated within the last hour, 
    - Backend: Controller for updating raises exception if **user.can_manage_order** = N.
3. FED-ADMIN can view all orders.  FED users have a choice of either viewing all orders or "active" orders.  An order is active for a FED user if **office code** of user and either the current or next status match.
   - If **user.is_admin**=N, UI will give option of viewing all orders or active orders
   - Backend: separate controllers for viewing all or active orders.  Records filtered based on rules.
4. State users can view either all orders where office code of user and the order match or "active orders".  An order is active for a FED user if office code of user and either the current or next status match.
   - If **user.is_admin=N**, UI will give option of viewing all orders or active orders
   - Backend: same controllers as backend but if state user, the controller for all orders will use a different query

# Security for Users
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

# Change Own Password
By default, all ADMIN users can change their own password and non ADMIN users cannot.  ADMIN users can modify the setting for any users they can update.
- UI: Hide Change Password option if user.can_update_own_password=N
- Backend: Controller will raise exception if user.can_update_own_password=N
- Attributes: user.can_update_own_password

# Fed Staff Security

- FED-ADMIN can do anything
- FED-HOSS can 
  - add orders, 
  - update orders that are in status HOSS-RECEIVED or HOSS-xxxx, with exception that status can only be advanced to next status
  - revert status AOC-RECEIVED to HOS-xxxx based on rules for reverting
- FED-HOSS-
  
| User | Is Admin | Manage User | Manage Order| Self Update Password|
|------|----------|-------------|-------------|---------------------|
| FED-AOC | N | N | N | N |
| FED-HOSS | N | N | Y | N |
| FED-MAIL | N | N | N | N |
| FED-ADMIN | Y | Y | Y | Y |
| FED-AOC-ADMIN | N | Y | N | Y |
| FED-HOSS-ADMIN | N | Y | Y | Y |
| FED-MAIL-ADMIN | N | Y | N | Y |


# State Staff Security

Below shows security for MA-02 and MA-02-ADMIN state staff, same concept would apply to all state staff. 
| User | Is Admin | Manage User | Manage Order|
|------|----------|-------------|-------------|
| MA-02 | N | N | N |
| MA-02-ADMIN | N | Y | N |

# Appendix: Resources used for backend authentication

To implement security, two tutorials were used: https://www.bacancytechnology.com/blog/flask-jwt-authentication and 
https://www.bezkoder.com/react-hooks-jwt-auth/.  Since the two tutorials were written separately, the flask app was tested 
with postman and then the react tutorial was modified to match up with what the flask was expecting.  This took some work
to do.

