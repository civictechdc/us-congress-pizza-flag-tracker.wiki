# Update Flag screen (does not apply to congressional office)
| Status | Offices Can Update Orders with the Following Status | Office Can Update Order to this Status | Comments |
|------|------|------|------|
|HOSS_RECEIVED|HOSS|HOSS|Only HOSS can set the status of an order that is at HOSS_RECEIVED and can set an order to that status
|HOSS_VERIFIED|HOSS,AOC|HOSS,AOC|Only HOSS and AOC can set the status of an order that is at HOSS_VERIFIED and can set an order to that status.  AOC would would change status of an order with that status to advance and back to that status to revert.|
|AOC_RECEIVED|AOC|AOC,MAIL|Only AOC can change the status of an order once it is marked as received.  AOC can progress the status to received.  AOC and MAIL can both revert an order to this status if they have permission to change the status of the order.|
|AOC_FLOWN (optional)|AOC|AOC,MAIL|Only AOC can change the status of an order once it is marked as received.  AOC and MAIL can both revert an order to this status if they have permission to change the status of the order.|
|MAIL_RECEIVED|MAIL|STAFF|Only MAIL can change the status of an order once it is marked as received.  Since there is only one status for MAIL, only STAFF can revert to MAIL_RECEIVED|
|STAFF_RECEIVED|STAFF|STAFF|Only Staff can change status once marked as received and only STAFF can mark it as received.|
|STAFF_CLOSED|STAFF|STAFF|Only 
CONST_NOTIFIED|STAFF|STAFF|

## Option 2: Only allow changes from certain statuses and to certain statuses based on office code.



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
    * "transition_office_code": FED-AOC

    * "description": "AOC received flag from HOSS",
    * "status_code": "AOC_RECEIVED"
    * "office_code": FED-AOC
    * "transition_office_code": FED-HOSS

    * "description": "AOC has flown flag and added certificate",
    * "status_code": "AOC_FLOWN"
    * "office_code": FED-AOC
    * "transition_office_code": FED-HOSS

    * "description": "Mail Services picked up flag from AOC",
    * "status_code": "MAIL_RECEIVED"
    * "office_code": FED-MAIL
    * "transition_office_code": FED-HOSS

    * "description": "Congressional Staffer received flag",
    * "status_code": "STAFF_RECEIVED"
    * "office_code": STATE
    * "transition_office_code": FED-MAIL

    * "description": "Staffer order closed (Flag ready for shipment)",
    * "status_code": "STAFF_CLOSED"
    * "office_code": STATE

    * "description": "Constituent notified",
    * "status_code": "CONST_NOTIFIED"
    * "office_code": STATE

    * "description": "Order canceled",
    * "status_code": "CANCELED"
