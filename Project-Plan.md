# Calculation Processes
## Manual Calculation for Retail Commissions of Salespersons
1. Filter the MSR table to show only the rows whose completion date falls within the quarter of concern and whose status is "Passed".
2. Get the first row of the filtered table. Match its Student NRIC with the CW table's Identity Document Number to determine the salesperson from the CW table's Agent Name column and the closed won date from the CW table's Opportunity Closed Date column.
3. Determine the salesperson's closed won sales on the closed won month by filtering the CW table to show only the rows corresponding to that salesperson and the month of the closed won date.
4. Determine the salesperson's withdrawn sales on the closed won month by checking if the filtered CW table corresponds to a "Withdrawn NON-SOC" MSR. If it does, the CW row's amount is added to the salesperson's withdrawn sales.
5. Determine the salesperson's total sales by subtracting the withdrawn sales from the closed won sales.
6. Determine the commission percentage based on the salesperson's total sales for that month.
7. Determine the course module fee based on the module name indicated in the MSR table by looking it up on the course list.
8. Calculate the salesperson's commission amount for the current "sales" by multiplying the course module fee with the commission percentage.
9. Go to the next row, then repeat from step 2.
10. Once all rows have been traversed, get the total commission amount for each salesperson.
11. ~Calculate the team leaders' commissions by getting the total sales of all the salespersons under that team leader and multiplying it by the commission percentage based on the commission schema (for team leaders).~
## Pseudocode for Retail Commissions of Salespersons
1. Extract uploaded MSR and CW files into data frames.
2. Preprocess the data frame columns: set their data types, drop rows with blank required fields, and initialize additional columns.
3. Keep a copy of the unfiltered MSR data frame (call this the MSR master data frame).
4. Filter the MSR data frame to only show rows within the indicated quarter and whose module status is "Passed".
5. Sort the CW data frame by their opportunity closed date in ascending order (from oldest to latest).
6. Remove duplicates from the CW data frame (so that an MSR only gets mapped to the latest CW date in cases when the student NRIC corresponds to more than one identity document number). Rows are defined as duplicates when they have the same identity document number and course name. Keep only the row whose opportunity closed date is the latest.
7. Populate MSR data frame's module fee column based on the module fee data (stored in the database).
8. Populate MSR data frame's closed won date and salesperson columns by merging the CW data frame into it (intersecting on student NRIC and identity document number).
9. Get the closed won sales by filtering the CW data frame to show only the rows whose agent name is the MSR's salesperson and whose opportunity closed date falls in the MSR's closed won month. The sum of this filtered data frame's amount will be the closed won sales.
10. Get the withdrawn sales by making use of the filtered CW data frame. For each of its rows, filter the MSR master data frame to show only the MSRs whose student NRIC matches the row's identity document number and whose enrollment status is "Withdrawn NON-SOC" or "Withdrawn NON-SOC_Attrition". If the filtered MSR master data frame has at least one row, add the filtered CW row's amount to the withdrawn sales.
11. Get the total sales by subtracting the withdrawn sales from the closed won sales.
12. Get the percent commission based on the total sales. Refer to the retail schema for salespersons.
13. Get the payable commission by multiplying the module fee by the percent commission divided by 100.
14. Put the calculated values into the MSR data frame.
15. Display the report.
## Manual Calculation for Retail Commissions of Team Leaders
## Pseudocode for Retail Commissions of Team Leaders
## Manual Calculation for Enterprise Commissions
## Pseudocode for Enterprise Commissions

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
