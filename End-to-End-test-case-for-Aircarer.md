# Below is a comprehensive list of test cases for AirCarer, designed for Property Managers, Cleaners, Admins, and the overall system functionality.
# 1. Property Manager Test Cases
## 1.1 Registration and Login


# Administrator Test Cases
# Test Case 1:
 Admin Login Process with Valid Credentials
## Test ID: TC001
### Description: 
Verify that an admin can successfully log in using valid credentials and access the admin dashboard.
### Preconditions:
 The admin user must have a valid username/email and password, and the account must be active.
### Test Steps:
1. Open the application and navigate to the Login Page.
1. Enter the admin’s email/username and password in the respective fields.
1. Click the "Login" button to submit the credentials.
1. Verify that the admin is redirected to the Admin Dashboard after successful login.
### Expected Outcome:
The admin is successfully redirected to the dashboard with full access to admin functionalities.
 
# Test Case 2:
 Admin Login Process with Invalid Credentials
## Test ID: TC002
### Description: 
Verify that an error message is displayed when an admin attempts to log in with invalid credentials.
### Preconditions: 
The admin does not have correct username/email and password or deliberately enters incorrect credentials.
### Test Steps:
1. Open the application and navigate to the Login Page.
1. Enter an incorrect username/email and password in the respective fields.
1. Click the "Login" button to submit the credentials.
1. Observe the system's response and check for the error message.
### Expected Outcome:
The system displays the error message: "Invalid username or password," and the user remains on the login page.
# Test Case 3: 
View User Accounts
## Test ID: TC003
### Description:
 Verify that the admin can view and filter user accounts based on roles.
### Preconditions:
 Admin must be logged into the system with access to the "User Management" section.
### Steps:
1. Navigate to the "User Management" section from the admin dashboard.
1. View the list of all users displayed on the page.
1. Apply a filter by role (e.g., Cleaners, Property Managers).
1. Confirm that the list updates to show users based on the selected role.
### Expected Outcome:
The user accounts are displayed accurately based on the applied filters.
# Test Case 4:
 Activate/Deactivate User Account
## Test ID: TC004
### Description: 
Verify that the admin can activate or deactivate a user account.
### Preconditions: 
Admin must be logged into the system with access to the "User Management" section.
### Steps:
1. Navigate to the "User Management" section and select a user from the list.
1. Click on the "Activate" or "Deactivate" button corresponding to the selected user.
1. Confirm the action when prompted by the system.
1. Verify that the user account status updates accordingly.
### Expected Outcome: 
User account status is successfully updated to "Activated" or "Deactivated" based on the action performed.
# Test Case 5:
 Dispute Resolution
## Test ID: TC005
### Description:
 Verify that disputes can be viewed, resolved, and closed successfully, with notifications sent to the involved parties.
### Preconditions:
 Admin must be logged into the system with access to the "Disputes" section, and there must be active disputes in the system.
### Steps:
1. Navigate to the "Disputes" section from the admin dashboard.
1. Select a reported issue from the list of disputes.
1. Review the details of the issue and perform necessary actions to resolve it.
1. Close the case and confirm the resolution in the system.
### Expected Outcome:
 Dispute status changes to "Resolved," and both parties receive notifications in their preferred languages.
# Test Case 6: 
Monitor Job Progress
## Test ID: TC006
### Description:
 Verify that admins can monitor ongoing job progress, view details, and reassign cleaners if needed.
### Preconditions:
 Admin must be logged into the system with access to the "Ongoing Jobs" section, and there should be active jobs in progress.
### Steps:
1. Navigate to the "Ongoing Jobs" section from the admin dashboard.
1. Select a specific job to view its details, including assigned cleaner, timeline, and status.
1. If required, reassign the job to a different cleaner by selecting from the available list.
1. Confirm the reassignment and update the job status in the system.
### Expected Outcome:
 Job status is updated successfully, and reassignment notifications are sent to the concerned cleaner and property manager.
# Test Case 7: 
Generate Report
## Test ID: TC007
### Description:
 Verify that the admin can generate and download reports for a selected time period with accurate data.
### Preconditions: 
Admin must be logged into the system with access to the "Reports" section, and the system must have data for the selected time period.
### Steps:
1. Navigate to the "Reports" section from the admin dashboard.
1. Select the desired time period (e.g., last week, month, or custom range) using the provided filters.
1. Click on "Generate Report" and wait for the system to compile the data.
1. Once generated, download the report in the preferred format (e.g., PDF, Excel).
### Expected Outcome: 
The report is generated with accurate data and is successfully downloaded in the selected format.
# Test Case 8: 
Manage Service Categories
## Test ID: TC008
### Description: 
Verify that the admin can add a new service category in the system and save the changes.
### Preconditions:
 Admin must be logged into the system with access to the "Service Settings" section.
### Steps:
1. Open the "Service Settings" section from the admin dashboard.
1. Click on the option to add a new service category.
1. Enter the name and details of the new service category.
1. Save the changes and confirm the addition.
### Expected Outcome:
 New service category is successfully added and immediately reflected in the system.
# Test Case 9:
 Receive System Alert
## Test ID: TC009
### Description: 
Verify that system alerts are received, viewed, and resolved by the admin.
### Preconditions: 
Admin must be logged into the system, and there must be a trigger event that causes a system alert (e.g., job failure).
### Steps:
1. Trigger a system alert (e.g., job failure or critical error) within the system.
1. Navigate to the "Alerts" section from the admin dashboard.
1. View the alert details and take necessary actions to resolve the issue.
1. Mark the alert as resolved and document the updates in the system.
### Expected Outcome:
 The alert is marked as resolved, and relevant updates or actions taken are documented in the system.
# Test Case 10: 
Language Toggle (English/Chinese)
## Test ID: TC010
### Description: 
Verify that the language toggle function works correctly, allowing users to switch seamlessly between English and Chinese.
### Preconditions: 
The system must support both English and Chinese, and the user must be logged into the dashboard.
### Steps:
1. Toggle the language setting between English and Chinese from the dashboard.
1. Navigate through different sections of the dashboard (e.g., user management, ongoing jobs, reports).
1. Ensure that all UI elements, text, and labels switch appropriately to the selected language.
### Expected Outcome:
 All elements on the dashboard, including text and UI components, switch seamlessly between English and Chinese without any layout or content issues.
# Test Case 11:
 Register a New Building Asset
## Test ID: TC011
### Description:
 Verify that the admin can successfully register a new building asset and view it on the dashboard.
### Preconditions:
 Admin must be logged into the system with access to asset management functionalities.
### Steps:
1. Admin logs into the system.
1. Navigate to the asset management section and click to add a new asset.
1. Enter the asset details (e.g., washing machine, location, value).
1. Save the asset details.
### Expected Outcome: 
The new asset (e.g., washing machine) appears in the dashboard with accurate details such as type, location, and price.
# Test Case 12:
 Update Asset Usage
## Test ID: TC012
### Description:
 Verify that the platform correctly updates stock usage and triggers a low stock alert.
### Preconditions:
 Cleaner must have access to the asset usage reporting feature, and stock levels must be predefined.
### Steps:
1. Cleaner reports the usage of 5 sheets on the platform.
1. The platform updates the stock count to reflect the used quantity.
1. If stock falls below the predefined threshold, a low stock alert is triggered.
1. Admin is notified if the stock threshold is reached.
### Expected Outcome: 
The remaining stock count decreases, and the admin is notified with an alert when the threshold is reached.
# Test Case 13:
 Low Stock Notification
## Test ID: TC013
### Description:
 Verify that the admin receives a low stock notification when stock reaches the predefined threshold.
### Preconditions: 
Stock threshold must be defined, and the system must have a stock notification feature.
### Steps:
1. Stock level reaches the predefined threshold (e.g., 10 sheets remaining).
1. Admin receives a low stock notification.
1. Admin replenishes stock by following the instructions provided.
1. Admin updates the stock after replenishment.
### Expected Outcome:
 A low stock notification is displayed in the dashboard with actionable instructions to replenish the stock.
# Test Case 14:
 Maintenance Alert
## Test ID: TC014
### Description:
 Verify that the platform detects asset issues, generates maintenance tickets, and allows the admin to resolve the issue.
### Preconditions:
 Asset monitoring system must be active and configured to detect issues.
### Steps:
1. The platform automatically detects an issue with an asset.
1. A maintenance ticket is logged for the detected issue.
1. Admin receives the alert, views the ticket, and resolves the issue.
1. Admin marks the ticket as resolved and the asset is updated to "Operational".
### Expected Outcome: 
The maintenance ticket is successfully closed, and the asset is marked as "Operational".
# Test Case 15:
 Generate Cost Report
## Test ID: TC015
### Description: 
Verify that the admin can generate and export a cost report for assets, including details on usage trends and stock replenishment.
### Preconditions:
 Admin must have access to the reporting module and relevant data for buildings and assets.
### Steps:
1. Admin accesses the "Reporting" module from the dashboard.
1. Admin filters the report by building or asset type.
1. Admin generates and exports the cost report.
### Expected Outcome:
 The report includes asset costs, usage trends, and stock replenishment history and is successfully exported in the chosen format (e.g., PDF, Excel).
# Test Case 16:
 Multilingual Asset Display
## Test ID: TC016
### Description:
 Verify that the asset dashboard displays correctly in different languages, including Chinese.
### Preconditions:
 The platform must support multilingual functionality and have Chinese language support.
### Steps:
1. Admin switches the language setting to Chinese.
1. Admin navigates to the asset dashboard.
1. Admin views the asset details.
### Expected Outcome:
 All asset details (e.g., location, status) display correctly in Chinese, ensuring accurate localization.
