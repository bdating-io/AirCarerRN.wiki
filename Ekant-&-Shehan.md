# 1. End-to-End Process and Use Case for Customers
## 1.1 Login and Signup
### Business Process:
Customers register and log in to the platform to post tasks, browse service providers, and manage bookings.
### Use Case:
1.  Open the AirCarer app.
1.  Tap "Login" if you already have an account or "Sign Up" for a new account.
1.  Enter your phone number and country, then tap Continue.
1.  Verify your identity by entering the 5-digit OTP sent to your phone.
1.  Use Google Authentication if preferred for quicker access.
1.  Log in to the platform and access your dashboard.
## 1.1 Test Cases for Account Login Process
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	background:#AEAAAA;
	mso-pattern:black none;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
-->


<body link="#0563C1" vlink="#954F72">


Use Case   ID | Test Case ID | Note | Steps
-- | -- | -- | --
US001 | TC001 | Verify login option   for existing users | 1.   Open the AirCarer app.     2. Tap "Login" if you already have an account.
US001 | TC002 | Verify sign-up option   for new users | 1.   Open the AirCarer app.     2. Tap "Sign Up" to create a new account.
US001 | TC003 | Verify phone number   and country entry | 1.   Enter your phone number.     2. Select your country from the dropdown.     3. Tap Continue.
US001 | TC004 | Verify OTP   authentication | 1.   Enter the 5-digit OTP sent to your phone.     2. Tap Continue to validate the OTP.
US001 | TC005 | Verify Google   Authentication option | 1.   Select Google Authentication.     2. Log in using your Google account credentials.
US001 | TC006 | Verify successful   login and dashboard access | 1.   Log in using verified credentials.     2. Ensure you are redirected to the dashboard.



</body>

</html>

* ________________________________________
## 1.2 Task Creation
### Business Process:
Customers create tasks to request cleaning or maintenance services from service providers.
### Use Case:
1.  Navigate to the "Need a Hand?" section on the homepage.
1.  Enter the task title and specify details such as:
1.  Cleaning type (e.g., Regular, End of Lease). Whether supplies are required from the cleaner. Property size and number of rooms.
1.  Choose a date for the task (specific date or flexible).
1.  Add a budget using the provided calculator.
1.  Upload photos (up to 10) to illustrate the cleaning requirements.
1.  Review the task summary and tap Post Your Request to publish it.
## 1.2 Test Cases for Task Creation Process
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">



<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	background:#AEAAAA;
	mso-pattern:black none;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
-->


<body link="#0563C1" vlink="#954F72">


Use Case   ID | Test Case ID | Note | Steps
-- | -- | -- | --
US002 | TC001 | Verify navigation to   "Need a Hand?" section | 1.   Open the application.     2. Tap on the "Need a Hand?" section on the homepage.
US002 | TC002 | Verify task title and   details entry | 1.   Enter the task title.     2. Specify cleaning type (e.g., Regular, End of Lease).     3. Indicate if supplies are required.     4. Enter property size and number of rooms.
US002 | TC003 | Verify task date   selection | 1.   Select a date for the task.     2. Choose a specific date or mark as flexible.
US002 | TC004 | Verify budget   calculation | 1.   Open the budget calculator.     2. Enter the budget amount.     3. Save the calculated value.
US002 | TC005 | Verify photo upload   functionality | 1.   Tap the upload button.     2. Upload up to 10 photos.     3. Confirm that all photos are uploaded.
US002 | TC006 | Verify task summary   review | 1.   Review all entered details.     2. Verify task title, cleaning type, budget, and photos.
US002 | TC007 | Verify task   publishing | 1.   Tap "Post Your Request".     2. Ensure task is published and confirmation is received.



</body>

</html>

________________________________________
## 1.3 Browse Tasks and Offers
### Business Process:
Customers browse through task offers and select suitable service providers.
### Use Case:
1.  Open the My Tasks section to view all posted tasks.
1.  Tap on a task to view details, offers, and service provider profiles.
1.  Review cleaner profiles, including:
> Completion rates.
> Ratings and reviews.
> Proposed pricing and timelines.
4.  Tap Accept Task to finalize a booking with your chosen cleaner.
## 1.3 Test cases for Task Management and Booking Process
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">


<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	background:#AEAAAA;
	mso-pattern:black none;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
-->


<body link="#0563C1" vlink="#954F72">


Use Case   ID | Test Case ID | Note | Steps
-- | -- | -- | --
US003 | TC001 | Verify navigation to   "My Tasks" section | 1.   Open the application.     2. Tap on the "My Tasks" section in the navigation menu.
US003 | TC002 | Verify task details   view | 1.   Select a posted task from the "My Tasks" section.     2. Check that task details, offers, and service provider profiles are   displayed correctly.
US003 | TC003 | Verify cleaner   profile details | 1.   Open a cleaner's profile from the task offers.     2. Review details such as completion rates, ratings, reviews, proposed   pricing, and timelines.
US003 | TC004 | Verify task   acceptance | 1.   Select a cleaner from the available offers.     2. Tap on "Accept Task".     3. Confirm the booking is finalized and a success message is displayed.



</body>

</html>

________________________________________
## 1.4 Profile and Account Management
### Business Process:
Customers manage their personal details, payment options, and preferences.
### Use Case:
1.  Navigate to the Account section.
1.  Update profile information such as name, location, and bio.
1.  Manage payment methods under the Payment Options section.
1.  Adjust notification preferences in Settings.
## Test cases for 1.4 Account Management Process
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">


<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	background:#AEAAAA;
	mso-pattern:black none;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
-->


<div data-message-author-role=assistant data-message-id=1142494a-32a6-471b-86fd-2b50af2dc422
dir=auto data-message-model-slug=gpt-4o>

<body link="#0563C1" vlink="#954F72">


Use Case   ID | Test Case ID | Note | Steps
-- | -- | -- | --
US004 | TC001 | Verify navigation to   the Account section | 1.   Open the application.     2. Tap on the "Account" section in the navigation menu.
US004 | TC002 | Verify profile update   functionality | 1.   Navigate to the "Profile" section.     2. Update information such as name, location, and bio.     3. Save the changes.     4. Ensure the updated information is displayed correctly.
US004 | TC003 | Verify management of   payment methods | 1.   Go to the "Payment Options" section.     2. Add, edit, or remove payment methods.     3. Save changes and confirm updates.
US004 | TC004 | Verify adjustment of   notification preferences | 1.   Navigate to the "Settings" section.     2. Adjust notification preferences (e.g., email, SMS, push   notifications).     3. Save changes and ensure preferences are updated correctly.



</body>

</html>

________________________________________
# 2. End-to-End Process and Use Case for Property Managers
## 2.1 Registration and Login
### Business Process:
Property managers register and log in to access features like task creation, monitoring, and property management.
### Use Case:
1.  Open the AirCarer app or website.
1.  Select "I am a customer" on the role selection screen.
1.  Register using email, phone number, or Google login.
1.  Agree to the terms of service and complete registration.
1.  Log in using your credentials to access the dashboard.
## .1 Test cases for Registration and Login
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">


<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	background:#AEAAAA;
	mso-pattern:black none;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
-->

<div data-message-author-role=assistant data-message-id=1142494a-32a6-471b-86fd-2b50af2dc422
dir=auto data-message-model-slug=gpt-4o>

<body link="#0563C1" vlink="#954F72">


Use Case   ID | Test Case ID | Note | Steps
-- | -- | -- | --
US001 | TC001 | Verify navigation to   the registration/login screen | 1.   Open the AirCarer app or website.     2. Confirm that the role selection screen is displayed.
US001 | TC002 | Verify role selection   functionality | 1.   On the role selection screen, select "I am a customer."     2. Confirm that the registration screen for customers loads successfully.
US001 | TC003 | Verify registration   with email | 1.   Enter a valid email address.     2. Fill in required registration details (e.g., name, password).     3. Agree to the terms of service.     4. Tap on "Register."
US001 | TC004 | Verify registration   with phone number | 1.   Enter a valid phone number and country.     2. Verify the phone number with the OTP.     3. Agree to the terms of service.     4. Complete the registration process.
US001 | TC005 | Verify registration   with Google login | 1.   Tap on the "Sign up with Google" option.     2. Select a Google account.     3. Confirm registration and agree to the terms of service.
US001 | TC006 | Verify login   functionality | 1.   Enter valid credentials (email/phone and password) on the login screen.     2. Tap "Login."     3. Ensure successful access to the dashboard.
US001 | TC007 | Verify access to   dashboard after login | 1.   Log in successfully.     2. Confirm that the dashboard displays features such as task creation,   monitoring, and property management.



</body>

</html>

________________________________________
## 2.2 Property Management
### Business Process:
Property managers add and manage properties to streamline task postings.
### Use Case:
1.  Navigate to the Property List section and tap Add Property.
1.  Enter property details, including:
> Address.
> Type of property (e.g., apartment, house).
> Number of bedrooms and bathrooms.
3.  Upload photos of the property for reference.
4.  View and manage a list of all added properties, complete with photos and details.
## 2.2 Test cases for Property Management
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">



<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	background:#AEAAAA;
	mso-pattern:black none;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
-->

<div data-message-author-role=assistant data-message-id=1142494a-32a6-471b-86fd-2b50af2dc422
dir=auto data-message-model-slug=gpt-4o>

<body link="#0563C1" vlink="#954F72">


Use Case   ID | Test Case ID | Note | Steps
-- | -- | -- | --
US002 | TC001 | Verify navigation to   the Property List section | 1.   Open the application.     2. Navigate to the "Property List" section in the menu.     3. Confirm that the section loads successfully.
US002 | TC002 | Verify adding a new   property | 1.   Tap on the "Add Property" button.     2. Enter the property details, including address, property type (e.g.,   apartment, house), and number of bedrooms and bathrooms.     3. Save the details.
US002 | TC003 | Verify photo upload   functionality for properties | 1.   Tap on the "Upload Photos" button during property addition.     2. Select photos from the device.     3. Confirm the photos are uploaded successfully.
US002 | TC004 | Verify viewing the   list of added properties | 1.   Navigate to the "Property List" section.     2. Verify that all added properties are displayed with details and photos.
US002 | TC005 | Verify editing   property details | 1.   Select a property from the list.     2. Tap on "Edit Property" to update details (e.g., address,   property type).     3. Save the changes and confirm updates are reflected.
US002 | TC006 | Verify deleting a   property | 1.   Select a property from the list.     2. Tap on "Delete Property."     3. Confirm the deletion and verify the property is removed from the list.



</body>

</html>

________________________________________
## 2.3 Task Monitoring
### Business Process:
Property managers track ongoing tasks to ensure timely completion.
### Use Case:
1.  Open the My Tasks section to view all active and completed tasks.
1.  Tap on a task to view assigned cleaners, progress timeline, and completion status.
## 2.3 Test cases for Task Monitoring
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">


<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	background:#AEAAAA;
	mso-pattern:black none;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
-->

<div data-message-author-role=assistant data-message-id=1142494a-32a6-471b-86fd-2b50af2dc422
dir=auto data-message-model-slug=gpt-4o>

<body link="#0563C1" vlink="#954F72">


Use Case   ID | Test Case ID | Note | Steps
-- | -- | -- | --
US003 | TC001 | Verify navigation to   the My Tasks section | 1.   Open the application.     2. Navigate to the "My Tasks" section in the menu.     3. Confirm the section loads successfully, displaying active and completed   tasks.
US003 | TC002 | Verify viewing   details of an active task | 1.   Select an active task from the "My Tasks" section.     2. View details such as assigned cleaners, progress timeline, and current   status.
US003 | TC003 | Verify viewing   details of a completed task | 1.   Select a completed task from the "My Tasks" section.     2. View details such as assigned cleaners, completion timeline, and final   status.
US003 | TC004 | Verify task progress   updates | 1.   Open an active task.     2. Check the progress timeline updates (e.g., task accepted, in progress,   completed).
US003 | TC005 | Verify task status   filter functionality | 1.   Use filters in the "My Tasks" section to view tasks by status   (e.g., Active, Completed).     2. Confirm the filtered tasks display correctly.



</body>

</html>

________________________________________
## 2.4 Account and Dashboard
### Business Process:
Property managers manage business details and view performance metrics.
### Use Case:
1.  Navigate to the Account section and update company details such as:
> Business name.
> Address.
> Verification documents.
2.  Access the Dashboard to track earnings, task completion rates, and overall performance metrics.
## 2.4 Test cases for Account and Dashboard
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">


<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	background:#AEAAAA;
	mso-pattern:black none;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
-->


<div data-message-author-role=assistant data-message-id=1142494a-32a6-471b-86fd-2b50af2dc422
dir=auto data-message-model-slug=gpt-4o>

<body link="#0563C1" vlink="#954F72">


Use Case   ID | Test Case ID | Note | Steps
-- | -- | -- | --
US004 | TC001 | Verify navigation to   the Account section | 1.   Open the application.     2. Tap on the "Account" section in the menu.     3. Confirm that the section loads successfully.
US004 | TC002 | Verify updating   company details | 1.   In the "Account" section, select "Company Details".     2. Update business name, address, and upload verification documents.     3. Save the changes and confirm that the details are updated.
US004 | TC003 | Verify viewing   earnings and task completion metrics | 1.   Open the "Dashboard" section.     2. Review earnings summary, task completion rates, and performance   metrics.     3. Ensure that the metrics display accurately based on the tasks completed.
US004 | TC004 | Verify tracking   overall performance metrics | 1.   On the "Dashboard", review overall performance metrics such as   tasks completed, customer ratings, and feedback.     2. Confirm that the performance data is displayed and up to date.



</body>

</html>

________________________________________
# 3. End-to-End Process and Use Case for Cleaners
## 3.1 Profile Setup
### Business Process:
Cleaners create a professional profile to attract clients and define their work preferences.
### Use Case:
1.  Fill in personal details, including:
> First Name and Last Name.
> Phone Number and Email Address.
> Upload a professional profile picture.
> Add verification documents like ID and police clearance.
2.  Define pricing for cleaning services:
> Studio.
> 1 Bedroom, 1 Bathroom.
> 2 Bedrooms, 2 Bathrooms.
3.  Set availability using a calendar:
> Specify workdays and time slots (e.g., 9 AM - 5 PM).
> Add breaks or multiple shifts if needed.
## 3.1 Test cases for Profile Setup
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">



<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ekant/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	border:.5pt solid windowtext;
	background:#AEAAAA;
	mso-pattern:black none;}
.xl66
	{border:.5pt solid windowtext;}
.xl67
	{border:.5pt solid windowtext;
	white-space:normal;}
-->


<div data-message-author-role=assistant data-message-id=1142494a-32a6-471b-86fd-2b50af2dc422
dir=auto data-message-model-slug=gpt-4o>

<body link="#0563C1" vlink="#954F72">


Use Case   ID | Test Case ID | Note | Steps
-- | -- | -- | --
US001 | TC001 | Verify filling in   personal details | 1.   Open the "Profile Setup" section.     2. Enter first name, last name, phone number, and email address.     3. Save the details and ensure they are displayed correctly.
US001 | TC002 | Verify uploading a   professional profile picture | 1.   Tap on the "Upload Profile Picture" button.     2. Select and upload a professional image.     3. Confirm that the picture is displayed correctly in the profile.
US001 | TC003 | Verify adding   verification documents | 1.   Navigate to the "Verification Documents" section.     2. Upload documents such as ID and police clearance.     3. Confirm that the documents are uploaded successfully and appear in the   profile.
US001 | TC004 | Verify defining   pricing for cleaning services | 1.   Navigate to the "Pricing" section.     2. Set prices for cleaning services for Studio, 1 Bedroom, 1 Bathroom, and   2 Bedrooms, 2 Bathrooms.     3. Save the pricing details and confirm they are displayed correctly.
US001 | TC005 | Verify setting   availability using a calendar | 1.   Go to the "Availability" section.     2. Specify workdays and time slots (e.g., 9 AM - 5 PM).     3. Add breaks or multiple shifts as needed.     4. Save the availability and confirm it is displayed correctly on the   calendar.



</body>

</html>

________________________________________
## 3.2 Task Browsing
### Business Process:
Cleaners browse tasks posted by customers and select suitable ones.
### Use Case:
* Open the Browse Tasks section to view available tasks.
* Use filters like location, task type, or budget to narrow down tasks.
* Tap on a task to view details and submit an offer, including your proposed timeline and price.
________________________________________
## 3.3 Task Acceptance
### Business Process:
Cleaners accept tasks and manage their progress through the system.
### Use Case:
* Tap Accept Task to confirm your interest in a job.
* Once the task is complete, update the status to Completed to notify the customer.
________________________________________
## 3.4 Skill and Language Settings
### Business Process:
Cleaners update their skills and languages to attract more customers.
### Use Case:
* Add skills in Skills Settings (e.g., deep cleaning, equipment handling).
* Specify languages spoken in Language Settings to better cater to diverse customers.
________________________________________
# 4. End-to-End Process and Use Case for Admin
## 4.1 User Management
### Business Process:
Admins manage user accounts to ensure compliance with platform guidelines.
### Use Case:
* Verify and approve new user registrations (cleaners and property managers).
* Deactivate accounts for policy violations or unresolved disputes.
________________________________________
## 4.2 Task Moderation
### Business Process:
Admins review posted tasks to ensure compliance and maintain quality.
### Use Case:
* Review all posted tasks for completeness and compliance with platform policies.
* Edit or remove tasks with inappropriate content.
________________________________________
## 4.3 Platform Analytics
### Business Process:
Admins track platform performance to identify areas for improvement.
### Use Case:
* Access the Reports section to view metrics like:
> Total completed tasks.
> User activity levels.
> Revenue reports.
* Use insights to optimize operations and improve the platform experience.


