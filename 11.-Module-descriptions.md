## Main apps
#### ecalendar_app
* Main ecalendar server app.
#### ecalendar_sup
* Supervisor for the ecalendar.
***
## Handlers
#### calendar_handler
* Handles request for a user's calendar.
#### component_handler
* Handles request for an specified event.
#### outbox_handler
* Handles the freebusy requests.
#### sign_up_handler
* Handles the POST request for sign-ups.
#### user_handler
* Handles request that inquire about a user.
***
## Database
#### ecalendar_db
* Connector between db and non-db modules.
#### ecalendar_db_calendar
* Responsible for the calendar data (events...).
#### ecalendar_db_credential
* Responsible for the users data (username, password, email...).
***
## Other
#### [ecalendar_transform](https://github.com/tortelio/ecalendar/wiki/06.-XML-response-generation)
* Creates the XML Responses.
#### [ecalendar_freebusy](https://github.com/tortelio/ecalendar/wiki/05.-Freebusy-availability-module)
* Creates the Response body for a freebusy Request.
***

[Home](https://github.com/tortelio/ecalendar/wiki)