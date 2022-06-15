# Calculating Next / Previous Legitimate Status
Next status:
- Next potential status is used to calculate next legitimate status.  
- By default, next potential status of an order is the status, that is the status, that proceeds the order status on the status list.  For the FED-MAIL account, if an order has a status of AOC_RECEIVED then the optional AOC_FLOWN is ignored and the next status is MAIL_RECEIVED.  If there is no next status on the status list, then the next potential status is blank.
- If the office code of the next potential status and the current user match, the legitimate status is set to the potential status, otherwise there is no legitimate status.

Previous Legitimate Status
- Previous potential status is used to calculate previous legitimate status.  
- Until log is created, previous potential status of an order is the status that is the status that precedes the order status on the status list.  After log is created, if previous status is optional, look it up in the log table.
- If the office code of the previous potential status and the current user match, the legitimate status is set to the potential status, otherwise there is no legitimate status.

# Creating, Updating, Deleting, Viewing Orders

**update user attributes to include (user.can_manage_orders, can_update_all_statusses)?**

![image](https://user-images.githubusercontent.com/73559781/173945401-ca32a7f2-c56f-4a93-910b-335e2cc06929.png)

1. If **can_manage_orders = N** (FED-AOC/MAIL, FED-AOC-ADMIN/MAIL-ADMIN, MA-01, MA-01-ADMIN ), user cannot manage orders:
    - Add Order menu option: Hide
    - Delete button on Order detail screen: Hide  
    - All fields should be plain text, non-updatable   
2. If **can_manage_orders** = Y and **can_update_all_statusses = Y** (FED-ADMIN), user can update all attributes:
    - enable all fields for update except status should be plain text, non-updateable
3. If **can_manage_orders = Y** and **can_update_all_statusses =N ** (FED-HOSS, FED-HOSS-ADMIN), user can update all attributes except status
    - enable all fields for update except status should be plain text, non-updateable

# Viewing All and Active Orders
1. Users have a choice of either viewing all orders or "active" orders.  
= Backend: Two routes, one for view all and one for view active/actionable orders
2. All orders:
   - If **can_view_all_orders = Y** (all FED users), users can view all orders
   - If **can_view_all_orders = N** (all state users), all orders option displays records where office code of user and order match.
3. Active orders:
   - If **can_update_all_statusses = Y** (FED-ADMIN), active orders excludes only CLOSED and CANCELLED orders
   - If **can_update_all_statusses = N** (all except FED-ADMIN), active orders are orders where there is a previous or a next legitimate status match
4. Backend: separate route for active orders

# Updating to Next Status
1. If next legitimate status match is not blank, Update Status button is displayed with the next legitimate status else it is disabled.
2. If previous legitimate status is not blank, Revert Status is displayed (see exception below if status is COMPLETED), otherwise Revert Status is hidden.  For now, it can display the previous status from the status list.  Once logs are created, system should use previous status of order.
3. If status is COMPLETED and office code of user and current order match and order was updated within the last hour, Revert Status is disabled.

Note: FED-ADMIN will never see Update or Revert Status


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

# Order Management

Fed Offices

| User | Privileges| View All Orders | Update All Statuses | Manage Orders (1) |
|------|----------|--------|--------------|----------------|
| FED-AOC |o View All Orders<br/>Update / Revert Status| Y | N | N | 
| FED-HOSS |o View All Orders<br/>Update / Revert Status<br/>o Manage Orders| Y | N | Y |
| FED-MAIL |o View All Orders<br/>pdate / Revert Status| Y | N | N |
| FED-ADMIN | o Create/Update/Delete Orders<br/>o Update Status to Any Value| Y | Y | Y | 
| FED-AOC-ADMIN |o View All Orders<br/>Update / Revert Status<br/>| Y | N | N |
| FED-HOSS-ADMIN |o View All Orders<br/>Update / Revert Status<br/>o Manage Orders (excluding status)| Y | N | Y |
| FED-MAIL-ADMIN |o View All Orders<br/>Update / Revert Status<br/>o Manage Mail Users| Y | N | N |

State Offices

| User | Privileges | View All Orders | Update All Status | Manage Orders | 
|------|----------|--------|--------------|----------------|
| MA-02 | o Update/Revert Status | N | N | N |
| MA-02-ADMIN | o Update/Revert Status<br/>| N | N | N |

(1) If Manage Orders is Y, user can create, update, and delete orders.  When the system is integrated this ability may be taken away and users can only update statuses.

## User Management

Fed Offices

| User | Privileges | Manage All Users (1) | Manage Users (2) | Update Own Password (3) | 
|------|----------|--------|--------------|----------------|
| FED-AOC | None| N | N | N |
| FED-HOSS | None| N | N | N |
| FED-MAIL | None| N | N | N |
| FED-ADMIN | o Manage All Users<br/>o Update All Passwords| Y | Y | Y |
| FED-AOC-ADMIN | o Mange AOC users | N | Y | Y |
| FED-HOSS-ADMIN | o Update AOC Passwords<br/>o Update Own Password | N | Y | Y |
| FED-MAIL-ADMIN | o Update MAIL Passwords<br/>o Update Own Password| Y | N | N | N | Y | Y |

State Offices

Below shows security for MA-02 and MA-02-ADMIN state staff, same concept would apply to all state offices.

| User | Privileges | Manage  All Users (1)| Manage Users (2) | Update Own Password (3) |
|------|----------|--------|--------------|----------------|
| MA-02 | None | N | N | N |
| MA-02-ADMIN | o Manage MA-02 users<br/>o Update MA-02 Passwords<br/>o Update Own Password<br/>| N | Y | Y |

(1) If Manage All Users is Y, user can add, update, delete, and change password of all users
(2) If Manage Office Users is Y, user can add, update, delete, and change password of users from the same office.
(3) Admin accounts can change their own password (as well as change password of non admins from the same office).  Non admins are not allowed to change their passwords since many people would share the same account.  

# Appendix: Resources used for backend authentication

To implement security, two tutorials were used: https://www.bacancytechnology.com/blog/flask-jwt-authentication and 
https://www.bezkoder.com/react-hooks-jwt-auth/.  Since the two tutorials were written separately, the flask app was tested 
with postman and then the react tutorial was modified to match up with what the flask was expecting.  This took some work
to do.

