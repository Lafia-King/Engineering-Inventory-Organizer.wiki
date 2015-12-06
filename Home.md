Welcome to the Engineering-Inventory-Organizer wiki!
This wiki will serve as a user manual for the software application developed to serve as an inventory management system for the computer laboratories at Ashesi University

### Login
This feature authenticates users who have direct access to all the tools in the inventory management system.

In order to login successfully, you need to make sure that the admin has added you as a user in the system. Follow the steps below to login. 
 * Run the index.php file  in the login folder.
 * Enter your username and password.
 * Click the submit button.
 * If you are unable to login, cross check your username and password. 

### Viewing a tool
This feature enables you to view all tools or a single tool from the database. Ideally, it is supposed to be the home view a user sees after successfully logging in to the application.

From the Dashboard folder do the following:
 * Run the index.php file. This would show you all tools in the database by default under the caption "Requests".
 * To view a tool click on "Equipment" on the left pane on the page.
 * Click on 'view' button beside a tool and you would be directed to a page to enable you view more details about a single tool (The default view on the dashboard only shows few prioritized details).
 * Click on another tab on the left pane if you want to navigate to some other page

### Search Tool

This feature focuses on allowing the user to easily search for tools in the database by their names.
To search for a tool providing you have already logged on:
* Click the search button by typing the name of the tool in space given
* View a list of the tools retrieved
* Select the preferred tool listed 
* Select the tool to view full details

### Checkout a tool

This feature allows the admin to checkout equipment for a user.

To checkout a tool you have to be the admin.

*The admin views the bookings that have been made
*The admin select the booking he wants to approve for checking out
*Admin enters the return date for the equipment to be checked out


### Booking a tool

This function allows a user to book a tool ahead of time.

To Book a tool:
*You must be a user 
*Viewing the list of available tools for booking
*Click book tool


### Add a tool
This function allows our user(administrator) to add new tools to the inventory manager. A form containing certain parameters as tool_id, tool_name, description, purchase date, supplier details, manufacturer details,lab(which lab it would be available in) is provided and the administrator fills them in and clicks the submit button to add to the database.
To be able to add a tool:
* You should have logged in with the instructions in the login feature
* Click the add tool button
* Fill in the form provided and submit the button
* If unable to add, check all  fields to make sure you have put in the right detail(i.e put in a number for tool_id not text,or you have skipped a required field)

### Editing tool details
This function allows our user to edit the details of a tool added to the inventory manager. If the details of a manufacturer or supplier changes, he can update it. Also, if the details entered initially were wrong he can then change it. 
To be able to edit a tool:
* You should have logged in with the instructions in the login feature
* Click the edit tool button
* Fill in the form with the necessary details and submit the button
* If unable to edit, check all  fields to make sure you have put in the right detail(i.e put in a number for tool_id not text,or you have skipped a required field)

### Delete/ Remove a tool 
This feature allows the administrator to remove a tool that no longer exist in the database or is sent out for repairs. There is a button that when pressed, goes into the database to find the id of the item that has been clicked on and removes it from the database.

To be able to do this:
* You should have logged in with the instructions in the login feature
* Click on a tool you wish to remove from the database
* Click the delete tool button 
* Confirm/Reject your choice when the pop up message comes up by choosing either yes/no and submit

### Add a user
This function allows the administrator to add new users based on user type(admin, student and regular users).

To be able to add a user:
* You should have logged in with the instructions in the login feature
* Navigate to the users button on the left 
* Click the add user button
* Fill in the form provided and submit the button
* If unable to add, check all  fields to make sure you have put in the right detail(i.e if you have skipped a required field)

### Editing user details
This function allows our user to edit the details of the users added to the inventory manager. If the details of a user changes, he can update it. Also, if the details entered initially were wrong he can then change it. 
To be able to edit a tool:
* You should have logged in with the instructions in the login feature
* Navigate to the users button on the left 
* Click the edit tool button
* Fill in the form with the necessary details and submit the button
* If unable to edit, check all  fields to make sure you have put in the right detail(i.e if you have skipped a required field)

### Add Manufacturer
This feature allows the user to add a new manufacturer to the system.
 
To add a manufacturer:
* Login with your credentials
* Click on the "Manufacturer" link
* Click on "add" on the manufacturer page
* Click on submit

### Update Manufacturer
This feature allows the user to update the details of an existing manufacturer in the system.
 
To add a manufacturer:
* Login with your credentials
* Click on the "Manufacturer" link
* Click on "edit" on the manufacturer page(by the manufacturer you want to edit)
* Click on submit

### Add Supplier
This feature allows the user to add a new supplier to the system.
 
To add a supplier :
* Login with your credentials
* Click on the "supplier" link
* Click on "add" on the suppliers page
* Click on submit

### Update Supplier 
This feature allows the user to update the details of an existing supplier in the system.
 
To add a manufacturer:
* Login with your credentials
* Click on the "Supplier" link
* Click on "edit" on the supplier page(by the supplier you want to edit)
* Click on submit