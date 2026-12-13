**TEST CASES**

1. **TC - 01: Navigate to the rooms section of the website**
    **Linked Story:** Story 1, Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Rooms" tab
    **Expected Result:** user is redirected to a page section with the  "Our Rooms"

2. **TC - 02: Navigate to the Booking section of the website**
    **Linked Story:** Story 1, Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Booking" tab
    **Expected Result:** user is redirected to "Check availability" button

3. **TC - 03: Navigate to the amenities section of the website**
    **Linked Story:** Story 1, Criterion 3
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Amenities" tab
    **Expected Result:** user is redirected to the amenities section of the site

4.  **TC - 04: Navigate to the location section of the website**
    **Linked Story:** Story 1, Criterion 4
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Location" tab
    **Expected Result:** user is redirected to the location section of the site that details the location, address and contact of the hotel

5. **TC - 05: Navigate to the rooms section of the website**
    **Linked Story:** Story 1, Criterion 5
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Contact" tab
    **Expected Result:** user is redirected to a page section with the  "Send Us a Message"

6. **TC - 06: Navigate to the rooms section of the website**
    **Linked Story:** Story 1, Criterion 6
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** N/A
    **Steps:** i. Click on the "Admin" tab
    **Expected Result:** user is redirected to the admin log in page

7. **TC - 07: Check available rooms where start date > end date**
    **Linked Story:** Story 2. Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** start date -  20/11/2026, end date - 30/11/2026
    **Test Steps:** i. Click on the "booking" tab
                    ii. scroll up and select dates as stated in test data
                    iii. click on "Check Availability" button
    **Expected Result:** user should be redirected to only rooms available available during the selected dates

8.  **TC - 08: Check available rooms where start date < end date**
    **Linked Story:** Story 2. Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** start date -  30/12/2026, end date - 20/11/2026
    **Test Steps:** i. Click on the "booking" tab
                    ii. scroll up and select dates as stated in test data
                    iii. click on "Check Availability" button
    **Expected Result:** user should recieve a validation errorr stating the start date is > end date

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

10. **TC - 10: Send message with only mandatory fields left empty**
    **Linked Story:** Story 3,Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** - 
    **Test Steps:** i. Click on the "Contact"
                    ii. Fill all other input fields aside mandatory/required fields
                    iii. click on the "Submit" button
    **Expected Result:** an error message in red and bolded detailing fields needed to be field is displayed
                
11. **TC - 11: Send message with all input fields empty**
    **Linked Story:** Story 3,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** - 
    **Test Steps:** i. Click on the "Contact"
                    ii. leave all input fields empty
                    iii. click on the "Submit" button
    **Expected Result:** an error message in red and bolded detailing fields needed to be field is displayed

12.  **TC - 12: Message sent by user appears in admin site**
    **Linked Story:** Story 3,Criterion 3
    **Pre-conditions:** Site is open on the homepage, a user has sent a message to the hotel
    **Test Data:** username - admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. fill the input fields with the credentials provided and click  on the "Login" button
                    iii. on the admin site, click on the "Messages" tab
                    iv. Click on the messaging bearing the name and Subject of message sent
    **Expected Result:** a modal form bearing all details of message sent should pop-up. details are: name, phone, email, subject, message

13. **TC - 13: Redirection to confirmation page upon booking**
    **Linked Story:** Story 4,Criterion 1
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** - 
    **Test Steps:** i. Click on the "Booking"
                    ii. Click on "Book Now" on any available room
    **Expected Result:** User should be redirected to a confirmation page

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
        Your booking has been confirmed for the folloing dates
        {{Start date}} {{end date}}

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

17. **TC - 17: Confirm Booking with valid data**
    **Linked Story:** Story 4,Criterion 3
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** first name - Sherif Deen, Last name - Ayuba telephone - +233241974530, ayubasherifdeen@gmail.com
    **Test Steps:** i. Click on the "Booking"
                    ii. Click on "Book Now" on any available room
                    iii. Click on the reserve now button
                    iii. Fill input fields with test data and leave one or multiple fields empty
                    iv. Click on reserve now button
    **Expected Result:** a red and bold text should appear, detailing the erorrs

18. **TC - 18: Log into admin site**
    **Linked Story:** Story 5,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admin, password - password
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
    **Expected Result:** user should be redirected to admin site

19. **TC - 18: Log into admin site**
    **Linked Story:** Story 5,Criterion 2
    **Pre-conditions:** Site is open on the homepage
    **Test Data:** username -admn, password - passwor
    **Test Steps:** i. Click on the "Admin" tab
                    ii. Fill input fields with test data(valid credentials)
                    iii. Click on the login button
    **Expected Result:** user should be redirected to admin site
