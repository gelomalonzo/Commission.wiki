# Version 1.0: Online Commission Calculator
## Overview
**Version 1.0** shall be a static website whose main function is to calculate sales commissions of salespersons and team leaders based on the user's uploaded data in CSV format.
## Development and Environment
* GitHub shall be used for version control and project management.
* The website shall be developed mainly using Python's Streamlit framework.
* The website shall be developed in two to three months' time (2-3 months).
* The website shall be deployed using Streamlit Cloud.
* The project shall designate the `dev` branch for staging and the `main` branch for production.
* The project shall have two deployment environments: one for staging and one for production.
## Features and Functionalities
1. :heavy_check_mark: The website will have a <u>**Home**</u> page that will serve as the landing page.
2. :heavy_check_mark: The website will provide a <u>**Data Input**</u> form found on the Home page. This will allow users to indicate the necessary details and upload the required files. 
3. The website will be able to <u>**calculate sales commissions**</u> based on the user's data input.
4. The website will display a <u>**Report**</u> of the calculated sales commissions.
5. The website will provide <u>**filter options**</u> for its report. The report will be filterable by quarter, by closed won date, by module completion date, by team leader, by salesperson, by type (retail and enterprise), and by paid status.
6. The website will provide the user the option to <u>**export the result as CSV**</u>. 
7. The website will provide the user the option to <u>**export the report as PDF**.
8. :heavy_check_mark: The website shall have a <u>**View Modules**</u> page where the user may view and edit the list of modules.
9. :heavy_check_mark: The website shall provide the user the option to <u>**export the modules list as CSV**</u> on the View Modules page.
10. :heavy_check_mark: The website shall have a <u>**Import Modules**</u> page where the user may append to, update, and replace the website's modules data.
11. :heavy_check_mark: The website shall have a <u>**View Schemas**</u> page where the user may view and edit the commission schema used for calculating sales commissions.
## Assumptions and Constraints
1. The website assumes that the users would not be dealing with data from five (5) fiscal years ago.
2. The website cannot store data. It will only handle what is fed in its Data Input form.
3. The website cannot keep track of the previous data it was fed with.
4. The website cannot track the paid status of the sales.
5. As per Streamlit Cloud's policies and limits, the website becomes inactive when it is not accessed for 7 days. Users will need to reactivate the website when it becomes inactive.

***

# Version 2.0: Simple Commission System
## Overview
**Version 2.0** shall be based on Version 1.0 but uses CSV files as data storage.
## Development and Environment
* GitHub shall be used for version control and project management.
* The system shall be developed mainly using Python's Streamlit framework.
* The system shall be developed in one to two months' time (1-2 months).
* The system shall be deployed using Streamlit Cloud.
* The project shall designate the `dev` branch for staging and the `main` branch for production.
* The project shall have two deployment environments: one for staging and one for production.
## Features and Functionalities
1. The system will have a <u>**Dashboard**</u> page that will serve as the landing page which displays the report of the current data it has.
2. The system will provide a <u>**Data Input**</u> form page where users may upload new data from a CSV file.
3. The system will be able to <u>**calculate sales commissions**</u> based on the user's data input.
4. The system will provide <u>**filter options**</u> for its report. The report will be filterable by quarter, by academic year, by closed won date, by module completion date, by team leader, by salesperson, by type (retail and enterprise), and by paid status.
5. The system will provide the user the option to <u>**export the report as PDF**.
6. The system shall have a <u>**Modules**</u> page where the user may view and edit the list of modules and their corresponding module fee.
7. The system shall have a <u>**Schema**</u> page where the user may view and edit the commission schema used for calculating sales commissions.
## Assumptions and Constraints
1. The system uses CSV files as storage which might make it vulnerable in terms of security.
2. As per Streamlit Cloud's policies and limits, the website becomes inactive when it is not accessed for 7 days. Users will need to reactivate the website when it becomes inactive.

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
