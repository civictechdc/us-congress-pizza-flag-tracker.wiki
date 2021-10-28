# Agenda
## Default Agenda

## Date: Mmm dd, yyyy (e.g., Jan 12, 2021)
### Attendees
### Status - see status section
### Proposed Agenda
  - Reviewing development status (Thad, Aaron, Ethan)
  - Looking at Merrit's combo box
  - Reviewing Ethan's UI proposal
  - Troubleshoot authorization issues

- Round robin for additional discussion items for 
  - demoing code (execute or show code) 
  - questions 
  - troubleshooting
  - main work project
  - other
- Prioritize and time box
- Discussion
  - TBD

### Main work project - ???
### Plans for upcoming week (round robin) - update status doc
### Retro (round robin) - see retro doc

## Oct 27, 2021
### Attendees
### Status - see status document
### Proposed Agenda
- Round robin for additional items for 
  - demoing code (execute or show code)
    - Drop-down vs Combobox UI Demo (Merritt)
  - questions 
    - what are the levels of authorization? (Aaron)
    - how does status link to a particular order? (Aaron)
    - overall structure of the front end. A sitemap would be very helpfull. (Aaron)
  - troubleshooting
    - getting 404 errors from backend since last Friday, have tried running restart.sh (Merritt)
    - cant makes calls to backend (Aaron)
```
127.0.0.1 - - [25/Oct/2021 15:33:49] "←[33mPOST /undefined/api/signin HTTP/1.1←[0m" 404 -
127.0.0.1 - - [25/Oct/2021 15:34:02] "←[33mPOST /orders/undefined/api/orders/create HTTP/1.1←[0m" 404 -
```
  - main work project
  - other
- Prioritize and time box
- Discuss refactor proposal: 
  - create actions directory and move action files
  - create controller directory, move controller files, and make controllers into classes(??) ***requires UI changes***
  - create a separate file for each model, create models directory, and move model files into model directory
  - rename class files to follow Python naming conventions, e.g. OrderActions.py to order_actions.py

- Schedule time to do the above refactoring
- UI proposal:
  - When user scans code, if user is not logged in, go to the log in screen and limit valid users where home office code starts with FED or matches the order.
  - After log in, display a screen that shows the details of the orders and prompts user to change status. Status will default to the next status. List will show the previous status, current status, and next status.
  - Requires a new screen on the frontend, a new route for that screen, and a route on the backend for only changing the status.
- demo: using table_record_to_json and table_to_json (Ethan)
- demo: mocking

## Main work project - ???

# Agenda: Status and Plan
## Default Status and Plan Agenda
### Date
#### Round Robin:
Rajinder
- Accomplished:
- Agenda topic (questions, roadblocks, topics, demo):
Thad
- Accomplished:
- Agenda topic (questions, roadblocks, topics, demo):
Ethan
- Accomplished:
- Agenda topic (questions, roadblocks, topics, demo): 
Terence
- Accomplished:
- Agenda topic (questions, roadblocks, topics, demo):
Aaron
- Accomplished:
- Agenda topic (questions, roadblocks, topics, demo):
Merritt
- Accomplished:
- Agenda topic (questions, roadblocks, topics, demo):
Rachel
- Accomplished (questions, roadblocks, topics, demo):
- Agenda topic: 
#### Final Agenda
Topic (time box)

# Agenda: Retro
## Default Retro Agenda
### Date
- How do you feel (one to two words)
- What did you like / learn?
- What would you do differently next time?



