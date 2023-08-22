# Calculation Process
## Manual Retail Commissions
1. Filter the MSR table to show only the rows whose completion date falls within the quarter of concern and whose status is "Passed".
2. Get the first row of the filtered table. Match its Student NRIC with the CW table's Identity Document Number to determine the salesperson from the CW table's Agent Name column and the closed won date from the CW table's Opportunity Closed Date column.
3. Determine the salesperson's total sales on the month of the closed won date by filtering the CW table to show only the rows corresponding to that salesperson and the month of the closed won date.
4. Determine the commission percentage based on the salesperson's total sales for that month.
5. Determine the course module fee based on the module name indicated in the MSR table by looking it up on the course list.
6. Calculate the salesperson's commission amount for the current "sales" by multiplying the course module fee with the commission percentage.
7. Go to the next row, then repeat from step 2.
8. Once all rows have been traversed, get the total commission amount for each salesperson.
9. Calculate the team leaders' commissions by getting the total sales of all the salespersons under that team leader and multiplying it by the commission percentage based on the commission schema (for team leaders).
## Pseudocode for Retail Commissions
1. 

***

# Version 1.0: Online Commission Calculator
## Overview
**Version 1.0** shall be a static website whose main function is to calculate sales commissions of salespersons and team leaders based on the user's uploaded data in CSV format.
## Development and Environment
* GitHub shall be used for version control and project management.
* The website shall be developed mainly using Python's Streamlit framework.
* The website shall be developed in one to two weeks' time.
* The website shall be deployed using Streamlit Cloud.
* The project shall designate the `dev` branch for staging and the `main` branch for production.
* The project shall have two deployment environments: one for staging and one for production.
## Features and Functionalities
1. The website will have a **Home** page that will serve as the landing page.
2. The website will provide a **Data Input** form found on the Home page. This will allow users to indicate the necessary details and upload the required files.
3. The website will be able to **calculate sales commissions** based on the user's data input.
4. The website will display a **Report** of the calculated sales commissions.
5. The website will provide **filter options** for its report. The report will be filterable by quarter, by closed won date, by module completion date, by team leader, by salesperson, by type (retail and enterprise), and by paid status.
6. The website will provide the user the option to **export the report as PDF**.
7. The website shall have a **Modules** page where the user may view and edit the list of modules and their corresponding module fee.
8. The website shall have a **Schema** page where the user may view and edit the commission schema used for calculating sales commissions.
## Assumptions and Constraints
1. The website cannot store data. It will only handle what is fed in its Data Input form.
2. The website cannot keep track of the previous data it was fed with.
3. The website cannot track the paid status of the sales. 

***

# Version 2.0: Simple Commission System
## Overview
**Version 2.0** shall be based on Version 1.0 but uses CSV files as data storage.
## Development and Environment
* GitHub shall be used for version control and project management.
* The system shall be developed mainly using Python's Streamlit framework.
* The system shall be developed in two to three weeks' time.
* The system shall be deployed using Streamlit Cloud.
* The project shall designate the `dev` branch for staging and the `main` branch for production.
* The project shall have two deployment environments: one for staging and one for production.
## Features and Functionalities
1. The system will have a **Dashboard** page that will serve as the landing page which displays the report of the current data it has.
2. The system will provide a **Data Input** form page where users may upload new data from a CSV file.
3. The system will be able to **calculate sales commissions** based on the user's data input.
4. The system will provide **filter options** for its report. The report will be filterable by quarter, by academic year, by closed won date, by module completion date, by team leader, by salesperson, by type (retail and enterprise), and by paid status.
5. The system will provide the user the option to **export the report as PDF**.
6. The system shall have a **Modules** page where the user may view and edit the list of modules and their corresponding module fee.
7. The system shall have a **Schema** page where the user may view and edit the commission schema used for calculating sales commissions.
## Assumptions and Constraints
1. The system uses CSV files as storage which might make it vulnerable in terms of security.

***

# Version 3.0: Sales Commission System
## Overview
**Version 3.0** shall be a sales commission system with its own database.
## Development and Environment (subject to change)
* GitHub shall be used for version control and project management.
* The system shall be developed mainly using Python's Django framework as its backend and Python's Streamlit framework as its frontend.
* The system shall be developed in three to six months' time.
* The system shall be containerized using Docker.
* The system shall make use of Docker Hub's MySQL image as its database host.
* The system shall be deployed using eduCLaaS' server.
* The project shall designate the `dev` branch for staging and the `main` branch for production.
* The project shall have two deployment environments: one for staging and one for production.
## Features and Functionalities

## Assumptions and Constraints
