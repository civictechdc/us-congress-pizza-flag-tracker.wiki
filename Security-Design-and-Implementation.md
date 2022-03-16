# Calculating Next / Previous Legitimate Status
Next status:
- Next potential status is used to calculate next legitimate status.  
- By default, next potential status of an order is the status that is the status that proceeds the order status on the status list.  For the FED-MAIL account, if an order has a status of AOC_RECEIVED then the optional AOC_FLOWN is ignored and the next status is MAIL_RECEIVED.  If there is no next status on the status list, then the next potential status is blank.
- If the office code of the next potential status and the current user match, the legitimate status is set to the potential status, otherwise there is no legitimate status.

Previous Legitimate Status
- Previous potential status is used to calculate previous legitimate status.  
- Until log is created, previous potential status of an order is the status that is the status that precedes the order status on the status list.  After log is created, if previous status is optional, look it up in the log table.
- If the office code of the previous potential status and the current user match, the legitimate status is set to the potential status, otherwise there is no legitimate status.

# Creating, Updating, Deleting, Viewing Orders

Attributes: can_manage_orders, can_update_all_statusses, is_fed 

1. If **can_manage_orders = N** (FED-AOC/MAIL, FED-AOC-ADMIN/MAIL-ADMIN, MA-01, MA-01-ADMIN ), user cannot manage orders:
    - Add Order menu option: Hide
    - Delete button on Order detail screen: Hide  
    - All fields should be plain text, non-updatable   
2. If **can_manage_orders** = Y and **can_update_all_statusses = Y** (FED-ADMIN), user can update all attributes:
    - enable all fields for update except status should be plain text, non-updateable
3. If **can_manage_orders = Y** and **can_update_all_statusses =N ** (FED-HOSS, FED-HOSS-ADMIN), user can update all attributes except status
    - enable all fields for update except status should be plain text, non-updateable
4. All users can only update the status to the next legitimate status or previous status using the Update and Revert status button,
    - If next legitimate status match is not blank, Update Status button is displayed with the next legitimate status else it is hidden.
    - If previous legitimate status is not blank, Revert Status is displayed (see exception below if status is COMPLETED), otherwise Revert Status is hidden.  For now, it can display the previous status from the status list.  Once logs are created, system should use previous status of order.
    - If status is COMPLETED and office code of user and current order match and order was updated within the last hour, Revert Status is disabled.

Note: FED-ADMIN will never see Update or Revert Status

6. If upadate_all_statusses = N (FED-HOSS/AOC/MAIL, FED-HOSS-ADMIN/AOC-ADMIN/MAIL-ADMIN, MA-01, MA-01-ADMIN), users have a choice of either viewing all orders or "active" orders.  
= Backend: Two routes, one for view all and one for view none
7. All orders:
   - If **can_view_all_orders = Y** (all FED users), users can view all orders
   - If **can_view_all_orders = N** (all state users), all orders option displays records where office code of user and order match.
8. Active orders are orders where there is a previous or a next legitimate status match
- Backend: separate route for active orders
# Creating, Updating, Viewing Users
Attributes: user.can_manage_all_users, user.can_manage_users

1. If **can_manage_users = N**, all options for managing users should be disabled
- hide Users menu option 
2. If **can_manage_orders = Y** and **can_manage_all_orders = Y** (FED-ADMIN)
- list all users
- on add and update screen, all fields are updatable input fields and provide LOV for **office_code**
3. If **can_manage_orders = Y** and **can_manage_all_orders=N** (FED-HOSS-ADMIN/AOC-ADMIN/MAIL-ADMIN/MA-01-ADMIN)
- list users with same office code
- on update screen, all fields are updatable input fields except for office code.
- on add screen, default to home office code of user
4. A logged in user can only update, inactivate, or update the password of a target user they can view
   - UI: Nothing to do since logged in user will not be able to access target users they can't view
   - Backend: Controllers will raise exception if user tries to update a user they can't view based on rules 1-3.

# Deleting a user
A user can delete any user they can view unless the target user has performed any database actions.
   - UI: If target user.performed_action=Y, disable Delete button.
   - Backend: Controller will raise exception if target user.performed_action=Y.  If user performs any action in db, user.performed_action is set to Y.

# Change Own Password
By default, all ADMIN users can change their own password and non ADMIN users cannot.  ADMIN users can modify the setting for any users they can update.
- UI: Hide Change Password option if user.can_update_own_password=N

# Fed Staff Security

- FED-ADMIN can do anything
- FED-HOSS can 
  - add orders
  - update orders that are in status HOSS-RECEIVED or HOSS-xxxx, with exception that status can only be advanced/reverted to next/previous legitimate status
- FED-AOC can advance/reverted to next/previous legitimate status
- FED-MAIL can advance/reverted to next/previous legitimate status
- FED-HOSS-ADMIN/AOC-ADMIN/MAIL-ADMIN can do same as non admin plus can manage users for their home office

| User | Privileges<img width=1000/>| View All Orders | Update All Statuses | Manage Orders | Manage All Users | Manage Office Users | Update Own Password | 
|------|----------|--------|--------------|----------------|---------------------|--------------------|-------|
| FED-AOC |Update / Revert Status| Y | N | N | N | N | N |
| FED-HOSS |Update / Revert Status<br/>Manage Orders| Y | Y | N | N | N |
| FED-MAIL |Update / Revert Status| Y | N | N | N | N | N |
| FED-ADMIN |Manage Orders<br/> Update Status to Any Value<br/> Manage All Users| Y | Y | Y | Y | Y | Y |
| FED-AOC-ADMIN |Update / Revert Status<br/>Mange AOC users| Y | N | N | N | Y | Y |
| FED-HOSS-ADMIN |Update / Revert Status<br/> Manage Orders (excluding status)<br/>Manage AOC Users<br/>Update Own/AOC Users’ Passwords| Y | N | Y | N | Y | Y |
| FED-MAIL-ADMIN |Update / Revert Status<br/>Manage Mail Users<br/>Update Own/Mail Users’ Passwords| Y | N | N | N | Y | Y |


# State Staff Security
<font size="+1">Description</font>
<font size="-1">Description</font>
Below shows security for MA-02 and MA-02-ADMIN state staff, same concept would apply to all state staff. 
| User | Privileges<img width=1000/> | View All Orders | Update All Status | Manage Orders | Manage  All Users| Manage Users | Update Own Password |
|------|----------|--------|--------------|----------------|---------------------|--------------------|-------|
| FED-AOC |Update / Revert Status| Y | N | N | N | N | N |
| FED-HOSS |Update / Revert Status<br/>Manage Orders| Y | Y | N | N | N |
| FED-MAIL |Update / Revert Status| Y | N | N | N | N | N |
| FED-ADMIN |Manage Orders<br/> Update Status to Any Value<br/> Manage All Users| Y | Y | Y | Y | Y | Y |
| FED-AOC-ADMIN |Update / Revert Status<br/>Mange AOC users| Y | N | N | N | Y | Y |
| FED-HOSS-ADMIN |Update / Revert Status<br/> Manage Orders (excluding status)<br/>Manage AOC Users<br/>Update Own/AOC Users’ Passwords| Y | N | Y | N | Y | Y |
| FED-MAIL-ADMIN |Update / Revert Status<br/>Manage Mail Users<br/>Update Own/Mail Users’ Passwords| Y | N | N | N | Y | Y |
| MA-02 | Update/Revert Status | N | N | N | N | N | Y |
| MA-02-ADMIN | Update/Revert Status<br/>Manage MA-02 users<br/>Update Own/Mail Users' Passwords| N | N | N | Y | Y | Y |

# Appendix: Resources used for backend authentication

To implement security, two tutorials were used: https://www.bacancytechnology.com/blog/flask-jwt-authentication and 
https://www.bezkoder.com/react-hooks-jwt-auth/.  Since the two tutorials were written separately, the flask app was tested 
with postman and then the react tutorial was modified to match up with what the flask was expecting.  This took some work
to do.

