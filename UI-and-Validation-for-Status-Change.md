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
1. office_code: HOSS; 
status description: Constituent request in
[Is there a state where HOSS can’t do anything for a long period so does not immidiately generate a flag and its code? Say, if it is to be flown in 6mo. We suspect a week or 2 passes before an actual flag gets attached to the QR code]
2. office_code: HOSS;
status description: HOSS verified as printed and scanned physical QR code
3. office_code: HOSS;
 Gets flag (physical delivery to AOC)
4. office code: AOC flag office;
status description:  office got flag
5.  office code: AOC flag office ;
status description: has flown flag/added certificate 
(OPTIONAL / date specified vs. soon as possible days)
6. office code: Mail Services
status description: picked up from AOC flag office
7. office code: [any of congression offices]
status description: Staffer gets flag from Mail services
8  office code: [any of congression offices]
Staffer order closed (can be: shipped)
[9  office code: [any of congression offices
Staffer constituent notified

[Is there ever a status of the flag which can be handled by multiple offices?