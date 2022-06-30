June 29, 2022
===
* Implemented all the filters for searching orders by status, state, office, and keyword
* Reworked login system so that it retains the filters after logging in and is a better user experience overall


June 8, 2022
===

* Refresh page now has a button to make sure you know it is resetting the database [Reset database confirmation page]
* Demo login links:

Fed Offices

| User | Privileges | Manage All Users (1) | Manage Users (2) | Update Own Password (3) | Demo login| 
|------|-----------|-----------------------|------------------|-------------------------|-----------|
| FED-AOC | None| N | N | N |  |


June 1, 2022
===

- The demo database can now be refreshed by visiting https://codefordc-flag.netlify.app/refresh .
- We continue to add functionality to the search/filter drop-downs--you should be able to search by state, office, or single status code. (Still to come: searching by multiple statuses, searching by keyword)

May 25, 2022
===
We’ve made a few updates over the last few weeks to tweak and fix some things at https://codefordc-flag.netlify.app/

	• un tilt the design
	• search/filter drop downs added to screen but not yet functional
	• Link to reset the demo database: `api/reset`
	• refactoring on the front end to make statuses show up clearer (gauges adjusted: status names instead of numbers)
	• log in menu design cleaned up, current user listed in top right corner (used to be inconsistent)

May 4, 2022
===

- Added status code labels to each gauge: https://github.com/codefordc/us-congress-pizza-flag-tracker-frontend/pull/107