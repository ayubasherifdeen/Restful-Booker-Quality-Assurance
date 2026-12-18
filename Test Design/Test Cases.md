**TEST CASES**

1. **TC - 01: Navigate to the rooms section of the website**
    **Linked Story:** Story 1, Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Rooms" tab
    **Expected Result:** user is redirected to a page section with the  "Our Rooms"
    **Actual Result:** user is redirected to a page section with the  "Our Rooms"
    **Status:** Pass

2. **TC - 02: Navigate to the Booking section of the website**
    **Linked Story:** Story 1, Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Booking" tab
    **Expected Result:** user is redirected to "Check availability" button
    **Actual Result:** user is redirected to "Check availability" button
     **Status:** Pass

3. **TC - 03: Navigate to the amenities section of the website**
    **Linked Story:** Story 1, Criterion 3
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Amenities" tab
    **Expected Result:** user is redirected to the amenities section of the site
    **Actual Result:** user is not redirected to any section
     **Status:** Fail

4.  **TC - 04: Navigate to the location section of the website**
    **Linked Story:** Story 1, Criterion 4
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Location" tab
    **Expected Result:** user is redirected to the location section of the site that details the location, address and contact of the hotel
    **Actual Result:** user is redirected to the location section of the site that details the location, address and contact of the hotel
     **Status:** Pass

5. **TC - 05: Navigate to the Contacts section of the website**
    **Linked Story:** Story 1, Criterion 5
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Contact" tab
    **Expected Result:** user is redirected to a page section with the  "Send Us a Message"
    **Actual Result:** user is redirected to a page section with the  "Send Us a Message"
     **Status:** Pass

6. **TC - 06: Navigate to the rooms section of the website**
    **Linked Story:** Story 1, Criterion 6
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Admin" tab
    **Expected Result:** user is redirected to the admin log in page
    **Actual Result:**   user is redirected to the admin log in page
     **Status:** Pass


7. **TC - 07: Check available rooms where start date < end date**
    **Linked Story:** Story 2. Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** start date -  20/11/2026, end date - 30/11/2026
    **Test Steps:** i. Click on the "booking" tab
                    ii. scroll up and select dates as stated in test data
                    iii. click on "Check Availability" button
    **Expected Result:** user should be redirected to only rooms available available during the selected dates
    **Actual Result:** user is redirected to only rooms available available during the selected dates
     **Status:** Pass

8.  **TC - 08: Check available rooms where start date > end date**
    **Linked Story:** Story 2. Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** start date -  30/12/2026, end date - 20/11/2026
    **Test Steps:** i. Click on the "booking" tab
                    ii. scroll up and select dates as stated in test data
                    iii. click on "Check Availability" button
    **Expected Result:** user should recieve a validation errorr stating the start date is > end date
    **Actual Result:** user did not receive a validation error, user was redirected to booking section
     **Status:** Fail

9.  **TC - 09: Send message with only mandatory input fields filled with valid data**
    **Linked Story:** Story 3, Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:**  -
    **Test Steps:** i. Click on the "Contact"
                    ii. Fill the mandatory fields with valid data
                    iii. click on "Submit" button
    **Expected Result:** user should get a display message confirming delivery of message. it should b in the format of:
                        Thank you for getting in touch with us {{user's first name}}
                        We'll get back to you about
                        {{Subject}}
                        as soon as possible
    **Actual Result:** user got a display message confirming delivery of message. it should b in the format of:
                        Thank you for getting in touch with us {{user's first name}}
                        We'll get back to you about
                        {{Subject}}
                        as soon as possible
     **Status:** Pass

10. **TC - 10: Send message with only mandatory fields left empty**
    **Linked Story:** Story 3,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** - 
    **Test Steps:** i. Click on the "Contact"
                    ii. Fill all other input fields aside mandatory/required fields
                    iii. click on the "Submit" button
    **Expected Result:** an error message in red and bolded detailing fields needed to be field is displayed
    **Actual Result:**an error message in red and bolded detailing fields needed to be field is displayed
     **Status:** Pass
                
11. **TC - 11: Send message with all input fields empty**
    **Linked Story:** Story 3,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** - 
    **Test Steps:** i. Click on the "Contact"
                    ii. leave all input fields empty
                    iii. click on the "Submit" button
    **Expected Result:** an error message in red and bolded detailing fields needed to be field is displayed
    **Actual Result:** an error message in red and bolded detailing fields needed to be field is displayed
     **Status:** Pass

12.  **TC - 12: Message sent by user appears in admin site**
    **Linked Story:** Story 3,Criterion 3
    **Pre-conditions:** Site is open on the homepage, a user has sent a message to the hotel
    **Test Data:** username - admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. fill the input fields with the credentials provided and click  on the "Login" button
                    iii. on the admin site, click on the "Messages" tab
                    iv. Click on the messaging bearing the name and Subject of message sent
    **Expected Result:** a modal form bearing all details of message sent should pop-up. details are: name, phone, email, subject, message
    **Actual Result:**a modal form bearing all details of message sent should pop-up. details are: name, phone, email, subject, message
     **Status:** Pass

13. **TC - 13: Redirection to confirmation page upon booking**
    **Linked Story:** Story 4,Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** - 
    **Test Steps:** i. Click on the "Booking"
                    ii. Click on "Book Now" on any available room
    **Expected Result:** User should be redirected to a confirmation page
    **Actual Result:** user is redirected to a confirmation page
     **Status:** pass

14. **TC - 14: Confirm Booking with valid data**
    **Linked Story:** Story 4,Criterion 4
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** first name - Sherif Deen, Last name - Ayuba telephone - +233241974530, ayubasherifdeen@gmail.com
    **Test Steps:** i. Click on the "Booking"
                    ii. Click on "Book Now" on any available room
                    iii. Click on the reserve now button
                    iii. Fill input fields with test data
                    iv. Click on reserve now button
    **Expected Result:** a confirmation message in the following format should appear: Booking Confirmed 
        Your booking has been confirmed for the following dates
        {{Start date}} {{end date}}
    **Actual Result:** a confirmation message in the following format appears: Booking Confirmed 
        Your booking has been confirmed for the following dates
        {{Start date}} {{end date}}
     **Status:** Pass

15. **TC - 15: Book with invalid data inputs**
    **Linked Story:** Story 4,Criterion 6
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** first name - Sherif Deen, Last name - Ayuba,telephone - +23324197453, ayubasherifdeen
    **Test Steps:** i. Click on the "Booking"
                    ii. Click on "Book Now" on any available room
                    iii. Click on the reserve now button
                    iii. Fill input fields with test data
                    iv. Click on reserve now button
    **Expected Result:** a red and bold text should appear, detailing the erorrs
    **Actual Result:** a red and bold text appears, detailing the erorrs
     **Status:** Pass

16. **TC - 16: Check the recording and existence of the successful booking on admin site**
    **Linked Story:** Story 4,Criterion 5
    **Pre-conditions:** a reservation has already been made by user and admin is on admin login page
    **Test Data:** username - admin, password - password
    **Test Steps:** i. Click on the "Admin"
                    ii. Fill the input data with the test data
                    iii. Click on the login button
                    iii. Click on the report tab
                   
    **Expected Result:** i.upon clicking report, user will be redirected to a calender
                         ii. Dates reserved are marked by deep blue background colours with name of booker and rooms in white text
    **Actual Result:** i.upon clicking report, user will be redirected to a calender
                         ii. Dates reserved are marked by deep blue background colours with name of booker and rooms in white text
     **Status:** Pass

17. **TC - 17: Confirm Booking with one or more empty input fields**
    **Linked Story:** Story 4,Criterion 3
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** first name - Sherif Deen, Last name - Ayuba telephone - +233241974530, ayubasherifdeen@gmail.com
    **Test Steps:** i. Click on the "Booking"
                    ii. Click on "Book Now" on any available room
                    iii. Click on the reserve now button
                    iii. Fill input fields with test data and leave one or multiple fields empty
                    iv. Click on reserve now button
    **Expected Result:** a red and bold text should appear, detailing the erorrs
    **Actual Result:** a red and bold text appear, detailing the erorrs
     **Status:** Pass

18. **TC - 18: Log into admin site with valid credentials**
    **Linked Story:** Story 5,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
    **Expected Result:** user should be redirected to admin site
    **Actual Result:** user is redirected to admin site
     **Status:** Pass

19. **TC - 19: Log into admin site with invalid credentials**
    **Linked Story:** Story 5,Criterion 3
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admn, password - passwor
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
    **Expected Result:** a red bolded text in red rectangle should appear about the input fields bearing the text: "Invalid Credentials"
    **Actual Result:**a red bolded text in red rectangle appear about the input fields bearing the text: "Invalid Credentials"
    **Status:** Pass

20. **TC - 20: Redirection to messages on admin site**
    **Linked Story:** Story 6,Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
                    iv. Click on the messages tab on the navbar
    **Expected Result:**user should be redirected to the messages page
    **Actual Result:** user is redirected to the messages page
    **Status:** Pass

21. **TC - 21: Open message to view full details**
    **Linked Story:** Story 6,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
                    iv. Click on the messages tab on the navbar
                    v. Click on any availble message
    **Expected Result:**a modal form should pop up, containing full message details
    **Actual Result:**modal form pops up, containing full message details
    **Status:** Pass

22. **TC - 22: Redirection to Rooms page on admin site**
    **Linked Story:** Story 7,Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
                    iv. Click on the Rooms tab on the navbar
    **Expected Result:**user should be redirected to the Rooms page
    **Actual Result:**user is redirected to the Rooms page
    **Status:** Pass

23. **TC - 23: Create new room with valid inputs**
    **Linked Story:** Story 7,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password, room # - 104/130, type - family, accessible - true, romm details - select all price-250
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
                    iv. Click on the Rooms tab on the navbar
                    v. fill the input fields with their related data in the test data
                    vi click on the create button
    **Expected Result:**1. Room should be added to the available room on the rooms page
                        2. Rooms should be available on front page(guest site)
    **Actual Result:** 1. Room  added to the available room on the rooms page
                       2. Rooms was not available on front page(guest site)
    **Status:** Fail
    
24. **TC - 24: Create new room with invalid inputs**
    **Linked Story:** Story 7,Criterion 2
    **Pre-conditions:** Site is open on admin page
    **Test Data:** *fields to change*           *New value*
                        Room #                      105
                        Type                        Single, Family, Suite, Double, Twin
                        Accessible                  True, false
                        Price                       -1, 0, 300, 1000000
                        Room details                 tick all
    **Test Steps:** i. Click on the Rooms tab on the navbar
                    ii. fill the input fields with their related data in the test data
                    iii. click on the create button
    **Expected Result:**1. Room should not be added to the available room on the rooms page
                        2. Validation error in red and bolded text stating "Failed to create room" should appear
    **Actual Result:**  1. Room is not added to the available room on the rooms page
                        2. Validation error in red and bolded text stating "Failed to create room" should appear
    **Result:** Pass

25. **TC - 25: Create new room with empty input fields**
    **Linked Story:** Story 7,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
                    iv. Click on the Rooms tab on the navbar
                    v. leave input fields empty
                    vi click on the create button
    **Expected Result:**1. Room should not be added to the available room on the rooms page
                        2. Validation error in red and bolded text stating "Failed to create room" should appear
    **Actual Result:** 1. Room is not added to the available room on the rooms page
                       2. Validation error in red and bolded text stating "Failed to create room" should appear
    **Status:** Pass

26. **TC - 26: Redirect to details page of already existing rooms**
    **Linked Story:** Story 9,Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
                    iv. Click on the Rooms tab on the navbar
                    v. click on any room
    **Expected Result:**user should be redirected to page that contains full details of room
    **Actual Result:** user is redirected to page that contains the full details of room
    **Status:** Pass

27. **TC - 27: Checking for room details**
    **Linked Story:** Story 9,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
                    iv. Click on the Rooms tab on the navbar
                    v. click on any room
    **Expected Result:**user should see the room number, features, price, bookings and reservations details.
    **Actual Result:** user is able to see the room number, features, price, booking and reservations details
    **Status:** Pass


28. **TC - 28: Delete already existing room**
    **Linked Story:** Story 8,Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
                    iv. Click on the Rooms tab on the navbar
                    v. click on THE "X" on of any room
    **Expected Result:**the said room should be removed from both admin site and front page
    **Actual Result:** said room was removed from both admin site and front page
    **Status:** Pass

29. **TC - 29: Modify room details with valid inputs**
    **Linked Story:** Story 9,Criterion 3
    **Pre-conditions:** Site is open and user is logged into admin site
    **Test Data:** *field to change*         *New Value*
                     1. Room                    108
                     2. Accessible              switch to alternative
                     3. features                tick or untick any items(s)
                     4. Room price                300
                     5. Description             this room is very spacious and with its many features, will definitely meet your needs
    **Test Steps:** i. change only field named in the test data
                    ii. click on the update button
                    iii. Check the details
                    iv. put the value back to its original before the change
    **Expected Result:** 1. Room shows 108
                         2. Details shows new settings
                         3. Features shows ticked items
                         4. Price shows 300
                         5. descriptions shows as is in the test data
    **Actual Result:**  1. Room shows 108
                         2. Details shows new settings
                         3. Features shows ticked items
                         4. Price shows 300
                         5. descriptions shows as is in the test data
    **Status:** Pass

30. **TC - 30: Input fields pop up upon clicking "reserve now"**
    **Linked Story:** Story 4,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Test Steps:** i. Click on the "Booking" tab
                    ii. Click on check availability button
                    iii. Click on the book now button
                    iv. Click on the reserve now button
    **Expected Result:** a form should display. The form should should contain the following fields: first name, last name, telephone, email; all should be required fields
    **Actual Result:** a form displays. The form contains the following fields: first name, last name, telephone, email; all should be required fields
    **Status:** Pass

31. **TC - 31: Reserve a room for when start date > end date"**
    **Linked Story:** Story 4,Criterion 2
    **Pre-conditions:** site is open on the home page
    **Test Data:**  start date: 19/12/2026, end date: 19/12/2026, first name: akose, last name: ameyaw, email: akose@gmail.com, phone: +233243456789
    **Test Steps:** i. Click on the "Booking" tab
                    ii. fill start and end date of availability with test data related
                    iii. Click on the check availability button
                    iv. Click on the reserve now button
                    v. fill input fields with related test data
                    vi. click on the reserve now button
    **Expected Result:** user should be met with an erorr message in bold, detailing cant book with start date > end date(inferred)
    **Actual Result:** site crashed with error log
    **Status:** Fail

32. **TC - 32: Reserve a room for 0 days"**
    **Linked Story:** Story 4,Criterion 2
    **Pre-conditions:** user has been redirected to the reservaiton page where start date = end date
    **Test Data:** first name: akose, last name: ameyaw, email: akose@gmail.com, phone: +233243456789
    **Test Steps:** i. Click on the reserve now button
                    ii. Click on check availability button
                    iii. Click on the book now button
                    iv. Click on the reserve now button
    **Expected Result:** user should be met with an erorr message in bold, detailing cant book with start date = end date(inferred)
    **Actual Result:** Site crashed with error log
    **Status:** Fail