**1. Auth**
* Must provide location of shop
* Splash page contains step by step instructions include background photo or video
* 2 options for sign-in & sign-up: provider or owner
* Once signed in, will be directed to the dashboard for their role 

**2. Notifications**
* Provider:
  * Provider receives notifications when a service is requested by a car owner
* Owner
  * Calculate next service date based on mileage or time passed
  * Clicking on a recommended service opens up a search of providers in the area 
  * Will have a custom search area for services outside of regular maintenance (e.g. repairs)
* BONUS: web sockets for real-time chat

**3. Dashboard**
* Provider:
  * Accepted appointments are displayed, including relevant details of date & location 
  * Clicking appt. leads to show page
  * Can CRUD any services which belongs to them
  * Separate list for completed and pending services : will have a button to click “Done” which will trigger 
    notification to owner and push in completed services list
  * *NOTE: We are focusing on in-shop services for now (later can add provider radius for house calls)*
* Owner:
  * CRD appointment requests

**4. Search**
  * using google map API? map box? 
  * Favorites - Owner can favorite a service provider 


