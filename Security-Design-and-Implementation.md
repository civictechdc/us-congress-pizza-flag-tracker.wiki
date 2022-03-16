# Calculating Next / Previous Legitimate Status
Next status:
- Next potential status is used to calculate next legitimate status.  
- By default, next potential status of an order is the status that is the status that proceeds the order status on the status list.  For the FED-MAIL account, if an order has a status of AOC_RECEIVED then the optional AOC_FLOWN is ignored and the next status is MAIL_RECEIVED.  If there is no next status on the status list, then the next potential status is blank.
- If the office code of the next potential status and the current user match, the legitimate status is set to the potential status, otherwise there is no legitimate status.

Previous Legitimate Status
- Previous potential status is used to calculate previous legitimate status.  
- Until log is created, previous potential status of an order is the status that is the status that precedes the order status on the status list.  After log is created, if previous status is optional, look it up in the log table.
- If the office code of the previous potential status and the current user match, the legitimate status is set to the potential status, otherwise there is no legitimate status.

# Security for Orders

Attributes: Manage Order, All Statusses, is_fed

1. Only FED-ADMIN and FED-HOSS can create and delete orders.   Implementation: If **can_manage_orders** = N (all users except FED-ADMIN, FED-HOSS, and FED-HOSS-ADMIN):
    - Add Order menu option: Hide
    - Delete button on Order detail screen: Hide  
    - Backend: Controller raises exception
2. FED-ADMIN can update all attributes of an order and update status to any value. FED-ADMIN will not see the Update Status (to next status) or Revert Status buttons 
    - If All Statusses = Y and Manage Orders = Y, enable all fields for update, enable save button, and hide Update and Revert status buttons
3. FED-HOSS/FED-HOSS-ADMIN can update all attributes to any value except status.  Status is disabled but can be changed using Update Status or Revert Status button,
    - If All Statusses = N and Manage Orders = Y, enable all fields except status for update, enable save button, and display Update and Revert status buttons if next and previous status are legitimate.
4. All other users can only update the status to the next legitimate status or previous status using the Update and Revert status button,
    - If **user.can_manage_orders**=N, all info listed as plain text
    - If next legitimate status match is not blank, Update Status button is displayed with the next legitimate status else it is hidden.
    - If previous legitimate status is not blank, Revert Status is displayed (see exception below if status is COMPLETED), otherwise Revert Status is hidden.  For now, it can display the previous status from the status list.  Once logs are created, system should use previous status of order.
    - If status is COMPLETED and office code of user and current order match and order was updated within the last hour, Revert Status is disabled.
    - Backend: 
      - Controller for updating orders raises exception if **user.can_manage_order** = N.  
      - Controller for updating status raises exception if status does not equal next legitimate status
      - Controller for reverting status raises exception if status does not equal previous legitimate status 
5. If user is not FED-ADMIN (all_statusses=N), users have a choice of either viewing all orders or "active" orders.  
= Backend: Two routes, one for view all and one for view none
6. All orders:
   - FED users can view all orders (is_fed=Y)
   - For state users, all orders option displays records where office code of user and order match.
7. Active orders are orders where there is a previous or a next legitimate status match

# Security for Users
Attributes: user.can_manage_all_users, user.can_manage_users, user.home_office_code, user.performed_action

1. Only admins (user with -ADMIN) can create users.  FED-ADMIN can create a user for any office, other users can only create users associated with their home office code. 
   - If logged in **user.can_manage_users**=N, hide Users menu option (currently only have Create User option, which will be replaced with Users option)
   - If logged in **user.can_manage_users**=Y and **user.can_manage_all_users=Y**, provide LOV for **office code**, otherwise default **office code** to logged in **user.office code**
   - Backend: Raise exception if (1) logged in **user.can_manage_users**=N or (2) logged in **user.can_manager_users**=Y and office codes of admin user and created user do not match
2. FED-ADMIN can view all users.  Other admin users can view users with the same home office code.  All other users cannot view users.
   - Backend: 
     - Listing: 
       - If logged in **user.can_manage_all_users**=Y, retrieve all.  
       - If logged in **user.can_manage_all_users=N** and **can_manage_users**=Y, retrieve all users where office code of logged in user and retrieved user match
       - If logged in **user.can_manage_users**=N, raise exception
     - Retrieve specific user
       - If logged in **user.can_manage_users**=N, raise exception
       - If logged in **user.can_manage_users**=Y, **user.can_manage_all_users**=N and office code of retrieved user and admin user do not match, raise exception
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


| User | Privileges| Is Fed | Manage Orders|Manage All Users| Manage Office Users | Update Own Password| 
|------|----------|--------|--------------|----------------|---------------------|--------------------|
|<img width=200/>|<img width=1000/><!-- img tag forces width of column to 1000 or less -->|
| FED-AOC |Update / Revert Status| Y | N | N | N | N |
| FED-HOSS |Update / Revert Status<br/>Manage Orders| Y | Y | N | N | N |
| FED-MAIL |Update / Revert Status| Y | N | N | N | N |
| FED-ADMIN |Manage Orders<br/> Update Status to Any Value<br/> Manage All Users| Y | Y | Y | Y | Y |
| FED-AOC-ADMIN |Update / Revert Status<br/>Mange AOC users| Y | N | N | Y | Y |
| FED-HOSS-ADMIN |Update / Revert Status<br/> Manage Orders (excluding status)<br/>Manage AOC Users<br/>Update Own/AOC Users’ Passwords| Y | Y | N | Y | Y |
| FED-MAIL-ADMIN |Update / Revert Status<br/>Manage Mail Users<br/>Update Own/Mail Users’ Passwords| Y | N | N | Y | Y |


# State Staff Security

Below shows security for MA-02 and MA-02-ADMIN state staff, same concept would apply to all state staff. 
| User |Privileges<img width=1000/>| Is Fed | Manage Orders| Manage All Users| Manage Office Users | Update Own Password| 
|------|----------|--------|--------------|----------------|---------------------|--------------------|
| MA-02 | Update/Revert Status | N | N | N | N | N | 
| MA-02-ADMIN | Update/Revert Status<br/>Manage MA-02 users<br/>Update Own/Mail Users' Passwords| N | N | N | Y | Y | 

# Appendix: Resources used for backend authentication

To implement security, two tutorials were used: https://www.bacancytechnology.com/blog/flask-jwt-authentication and 
https://www.bezkoder.com/react-hooks-jwt-auth/.  Since the two tutorials were written separately, the flask app was tested 
with postman and then the react tutorial was modified to match up with what the flask was expecting.  This took some work
to do.

