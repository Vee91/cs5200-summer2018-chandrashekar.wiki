### User - User relation
A user books a flight and employee is assigned as crew to a flight. Employee takes users on flight that they have booked.

### Domain object search :
In the home page user can search for origin or destination airports/cities(Domain objects). Auto complete(using api call) helps the user in selecting the domain objects.

### Domain object details :
Once decided on the origin and destination airport click on search to view available flights and their information and book ticket from there.

### User - domain object relation
User can book ticket(domain object) after searching in the previous step. Add passenger details and card details to book the ticket. Booking can be done only if user is logged in.

### User views domain objects
User can view the tickets booked through My Tickets link available in the menu. This link is only available if user is logged in.

### Domain object - domain object relation
A **ticket** is paid by **credit card**. A ticket contains one or more **flights**. A flight departs from and arrives at **airport**. Flight also has **airlines** and **aircraft** type

### Admin manages users
Log in as admin. Select Manage Users from drop down. All users are loaded into another drop down. Select a user to update or if you want to create a new user, fill the form below without selecting the user.