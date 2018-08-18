## UML Diagram

![](https://github.com/Vee91/cs5200-summer2018-chandrashekar/blob/master/Design.PNG)

## Domain Objects

* Flight: A flight captures data like its number, origin and destination, airline which operates that flight and the aircraft type.
* Schedule: A flight has to be scheduled first before it can be used to fly. By scheduling flight, it is given a departure and arrival time. A flight can be scheduled for different departure and arrival times because same flight can be used to fly on different days.
* Itinerary: Itinerary contains information such as origin, destination and duration. It can have multiple scheduled flights(connecting flights) to meet the itinerary or a single flight(non-stop) to go from origin to destination. Same scheduled flight can also be available in different itineraries. For example, consider flight 1 going from A -> B and flight 2 going from B -> C. Itinerary A -> C contains flights 1 and 2 and itinerary A -> B contains only flight 1.
* Booking: User can search itinerary and book the flights which are in itinerary. Single booking can have multiple flights.
* Credit Card: User can save credit card information to book quickly during check out. Credit card is used to pay for the booking.

## Users

* Anonymous: Anonymous users can search flights.
* User: To book a flight, user must log in using registered account. Logged in user can update profile, card information, book tickets, view booked tickets, cancel the booked tickets
* Employee: Employee can view the flights they are assigned to as crew members
* Admin: Admin can add/update/remove user, add passengers to existing booking, add credit card to user accounts, add/update flights, assign crew to scheduled flights