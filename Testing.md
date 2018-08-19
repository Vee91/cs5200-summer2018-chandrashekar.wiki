Note : booking flights may not work sometimes because I am using two different APIs and I could not find all the data I needed for airports and flight types. Some foreign key constraints may fail sometimes and only way is to select a different itinerary to book.

## Test Cases

### User - User relation
A user books a flight and employee is assigned as crew to a flight. Employee takes users on flight that they have booked.

### Domain object search :
Log in as alice. Go to home page by clicking on home in the menu.
In the home page user can search for origin or destination airports/cities(Domain objects). Auto complete(using api call) helps the user in selecting the domain objects. For example entering BOS in from or to field gives 6 results which include Boston Logan International Airport as first one. Results are sorted by importance and only major cities and airports are included

### Domain object details :
Prerequisite - successfully completed Domain object search part
Once decided on the origin and destination airport from previous step, select a travel date. Click on search to view all the flights leaving from the departure airport and arriving at destination. Additional information includes duration of travel, exact departure and arrival times and the airline which operates that flight and price to book that flight.

### User - domain object relation
Prerequisite - Completed the Domain object details part
Select a itinerary from the results and click on book to book the itinerary.Add passenger details and card details to book the ticket. If booking is successful, booking is done against that user and user is redirected to My Tickets page where all the tickets booked so far by the user can be viewed. 
For just viewing tickets booked - login as alice and click on My Tickets in the menu. 

### User views domain objects
User can view the tickets booked through My Tickets link available in the menu. This link is only available if user is logged in.

### Domain object - domain object relation
Log in as alice. Search flight and select a from and to fields. Add departure and return date. Click search. Search results contain different **itineraries **of different duration. Each itinerary contains one or many scheduled **flights**. Each flight has origin and destination **airport** and operating **airline**. 
Note that all the words in bold are domain objects.

### Admin creates user
Log in as admin and select manage users from drop down. Fill the form shown below and click on add user.

### Admin lists users
Log in as admin. Select Manage Users from drop down. All users are loaded into second drop down.

### Admin updates user
Log in as admin. Select Manage Users from the drop down. Select a user you want to update from the second drop down. Update the details and click on update.

### Admin deletes user
Log in as admin. Select Manage Users from the drop down. Select a user you want to delete from the second drop down. Delete the user.

### Other admin functionalities : 
Manage Passenger : Allows admin to add a passenger to an existing booking

Manage Card : Allows to add a credit card to an existing user.

Manage Flight : Add/Update flight. To add flight do not select anything in the second drop down. Just fill the form and submit. To update a flight, select one from the drop down and update.

Assign Crew : To assign crew to an exiting flight, select flight from the drop down and then select an employee to whom you want to assign the flight