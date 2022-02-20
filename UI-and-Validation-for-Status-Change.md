# Modify User Schema
Remove CAN_UPDATE_STATUS_FOR.  Not needed for new validation design.

# Modify Status Schema
OFFICE_CODE needs to be re-added to the data model  (Was removed due to a foreign key constraint error and field was not being used.  Since OFFICE_CODE can be "STATE" there should be no constraint). To add the office_code change models.py and run ./refresh.sh.

# Populate Status Office Code
add_statuses.py needs to be modified to populate office code.  Here is how the field should be populated:

    * "description": "Constituent request in",
    * "status_code": "HOSS_RECEIVED"
    * "office_code": FED-HOSS


    * "description": "HOSS verified as printed and scanned physical QR code",
    * "status_code": "HOSS_VERIFIED" 
    * "office_code": FED-HOSS

    * "description": "AOC received flag from HOSS",
    * "status_code": "AOC_RECEIVED"
    * "office_code": FED-AOC

    * "description": "AOC has flown flag and added certificate",
    * "status_code": "AOC_FLOWN"
    * "office_code": FED-AOC

    * "description": "Mail Services picked up flag from AOC",
    * "status_code": "MAIL_RECEIVED"
    * "office_code": FED-MAIL

    * "description": "Congressional Staffer received flag",
    * "status_code": "STAFF_RECEIVED"
    * "office_code": STATE

    * "description": "Staffer order closed (Flag ready for shipment)",
    * "status_code": "STAFF_CLOSED"
    * "office_code": STATE

    * "description": "Constituent notified",
    * "status_code": "CONST_NOTIFIED"
    * "office_code": STATE

    * "description": "Order canceled",
    * "status_code": "CANCELED"

# Front End
## Update Flag screen (does not apply to congressional office)
FED staff can update the status order screen that appears when scanning the QR code.  If any of these conditions apply, the user will get a prompt to confirm the change:
   - New status is neither the next or previous status of the current status.  Note that MAIL_RECEIVED is optional so you may get some incorrect warnings.  However, if they are using the Update Status Screen which should be the default, this will not be an issue.
   - FED STAFF (excluding FED-ADMIN): current-status.office_code != user.home_office_code and new-status.office_code != user.home_office_code
   - CONGRESSIONAL STAFF: does not apply, congressional staff do not have update privileges, they can only update through Update Status Screen

# Update Status Screen
When the user scans a QR code, the update status screen lets them either advance one status or revert.

## Advancing Status

### Calculating Next Status
By default, the calculated next status is the status in the status list that comes after the current status.  

### Calculating Next Status for AOC_FLOWN

If current status is AOC_FLOWN, rules are different. If current user is FED-MAIL, the next status on the list and the calculated status are both MAIL_RECEIVED  If the current user is a congressional staff, MAIL_RECEIVED Is skipped and the calculated next status is STAFF_RECEIVED.

### Disabling Advance Status

Update Status (advance) will be disabled if the the current user's home office code does not match the user's home office code, i.e. if any of these conditions apply:
- FED STAFF (does not apply to FED-ADMIN): next-status.home_office_code != user.home_office_code
s- CONGRESSIONAL STAFF: next-status.home_office_code != "STATE"
- there is no next status

## Reverting Status

### Calculating Previous Status

Log table can be queried to find the previous status once the log table is implemented. Until then, calculate previous status as is currently being done.

### Disabling Revert Status

Revert Status will be disabled if any of these conditions apply, i.e. the current use:
- there is no previous status
- FED STAFF (does not apply to FED-ADMIN): current-status.office_code != user.home_office_code
- CONGRESSIONAL STAFF: current-status.home_office_code != "STATE"

# Backend Update Status

- See other raise exception code for examples of raising exception.
- If office code of current user does not match office code of the status, raise exception AuthorizationError("You cannot update status.  Only users for office <office code of the status> can update.")
- Retrieve current status of order using the UUID
- Calculate previous and next status using same logic as front end
- If new status is neither previous or next status, raise exception ValueError("Invalid status transition")
