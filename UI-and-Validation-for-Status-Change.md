# Update Flag screen (does not apply to congressional office)
FED staff can update the status order screen that appears when scanning the QR code.  If any of these conditions apply, the user will get a prompt to confirm the change:
   - New status is neither the next or previous status of the current status.  Note that MAIL_RECEIVED is optional so you may get some incorrect warnings.  However, if they are using the Update Status Screen which should be the default, this will not be an issue.
   - FED STAFF (excluding FED-ADMIN): current-status.office_code != user.home_office_code and new-status.office_code != user.home_office_code
   - CONGRESSIONAL STAFF: does not apply, congressional staff do not have update privileges, they can only update through Update Status Screen

# Update Status Screen
When the user scans a QR code, the update status screen lets them either advance one status or revert.

Update Status will be disabled if the office code of both the next status and the current status do not match.  Specifically, if any of these conditions apply:
- last status
- FED STAFF (does not apply to FED-ADMIN): 
  - current-status.home_office_code != user.home_office_code AND 
  - next-status.home_office_code != user.home_office_code
- CONGRESSIONAL STAFF: 
  - current-status.home_office_code != "STATE" AND
  - next-status.home_office_code != "STATE" AND
  - current-status.home_office_code != "AOC_FLOWN" (because MAIL_RECEIVED is optional - could do more complex logic to handle additonal optional statuses)

Revert Status will be disabled if the previous status office code does not match.  Specifically, any of these conditions apply:
- current status is first status
- FED STAFF (does not apply to FED-ADMIN): previous-status.office_code != user.home_office_code
- CONGRESSIONAL STAFF: previous-status.home_office_code != "STATE"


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
    * "status_code": "CANCELED"nted as numbers.
