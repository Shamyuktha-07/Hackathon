GlobeTrotter is a travel planning web application that helps users:
* Create and manage trips
* Add multiple cities (multi-city travel)
* Plan activities for each city
* Track trip dates
* Estimate and view travel budget
* View itinerary visually
* Share their trip with others
It basically transforms confusing travel planning into a simple digital planner.

Major Modules & Their Role
1️⃣ Authentication (Login / Signup Screen)
User signs up → account stored in database
Password is encrypted using bcrypt
When user logs in → system generates JWT Token
Token is used to secure future requests
This satisfies:
✔ Login / Signup Requirement
✔ Security Requirement
2️⃣ Dashboard / Home Screen
Once user logs in, they see:
Welcome message
Plan New Trip button
Recently created trips
This satisfies:
✔ Dashboard Requirement
3️⃣ Create Trip Screen
User creates a trip with:
Trip Name
Trip Description
Start Date
End Date
Data gets stored in database in Trip model.
This satisfies:
✔ Create Trip Requirement
4️⃣ Trip List (My Trips)
User can:
View all trips
Open trip
Edit / Delete (extendable)
See summary
This satisfies:
✔ Trip List Requirement
5️⃣ Itinerary Builder Screen
Inside each trip user can:
Add Cities
Add dates for each city
Add activities for each city
Add cost for each activity
This satisfies:
✔ Multi-City Trip
✔ Activity Planning
✔ Date Assignment
