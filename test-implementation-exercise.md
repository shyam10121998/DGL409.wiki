**Test implementation exercise**

**1] Navigation Testing: **
Test Scenario: Verify Navigation Links
 
Objective: Ensure all navigation links and buttons lead to the correct pages. 

Steps: 
Each team member selects a different page of the FitFinder app. 
Click on each navigation link/button on the assigned page. 
Confirm that the correct page is loaded for each navigation action. 

Expected Result: All navigation links/buttons lead to the intended destinations without errors.

**2] Functionality Testing: **

Test Scenario: Validate Free Activities Toggle 

Objective: Confirm that the toggle for displaying free activities works accurately. 

Steps: 
Toggle the option to display only free activities. 
Perform searches for fitness activities in different locations. 
Verify that only free activities are displayed in the search results. 

Expected Result: Only free activities are shown when the toggle is enabled. 

**3] Database Testing: **

Test Scenario: Verify Data Retrieval 

Objective: Ensure accurate retrieval of activity information from the database. 

Steps:
 
Perform searches for fitness activities using different parameters. 
Compare the displayed data with the information stored in the database. 

Expected Result: Displayed activity information matches the data stored in the database.
 
**4] Security Evaluation: **

Test Scenario: Test Login Verification 

Objective: Validate the login verification function. 

Steps: 

Attempt to log in with both correct and incorrect credentials. 
Verify that access is granted with correct credentials and denied with incorrect ones. 

Expected Result: Access is granted only with correct login credentials.

**5] Speed Testing: **

Test Scenario: Evaluate Page Load Speed
 
Objective: Assess the loading speed of FitFinder across different devices. 

Steps: 

Open the FitFinder app on your smartphone, tablet, and laptop/desktop. 
Time how long it takes for the app to fully load on each device. 
Repeat the process multiple times and calculate the average loading time for each device. 

Expected Result: The app loads within an acceptable timeframe on all tested devices, ensuring optimal performance for users with varying devices and network conditions.

**6] API Integration Testing: **

Test Scenario: Situation: FitFinder relies on API integration to fetch activity data and provide users with accurate results based on their preferences. 

Task: Verify that the API integration is functioning correctly and delivering accurate data to FitFinder. 

Action:
 
Execute a test request to the API endpoint used for fetching activity data. Ensure that the API response contains relevant information such as activity name, location, description, and hours of operation. 
Test the functionality of the toggle switch for displaying only free activities. Verify that the API filters the results accordingly based on the toggle state.
 Validate the API response time to ensure that it meets performance requirements and does not cause delays in displaying activity results. 

Results: 

If the API responses contain accurate and relevant data, and the toggle functionality works as expected without causing delays, the API integration can be deemed successful. 

Any discrepancies or errors in the API responses should be noted for further investigation and resolution. 
Additionally, if the API response time exceeds acceptable limits, it may indicate performance issues that need to be addressed.
