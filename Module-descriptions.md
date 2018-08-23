### ecalendar_app.erl
* Main ecalendar server app.
### ecalendar_sup.erl
* Supervisor for the ecalendar.
### calendar_handler.erl
* Handles request for a user's calendar.
### component_handler.erl
* Handles request for an specified event.
### outbox_handler.erl
* Handles the freebusy requests.
### sign_up_handler.erl
* Handles the POST request for sign-ups.
### user_handler.erl
* Handles request that inquire about a user.
### ecalendar_db.erl
* Connector between db and non-db modules.
### ecalendar_db_calendar.erl
* Responsible for the calendar data (events...).
### ecalendar_db_credential.erl
* Responsible for the users data (username, password, email...).
### ecalendar_transform.erl
* Creates the XML Responses.
### ecalendar_freebusy.erl
* Creates the Response body for a freebusy Request.
***

[Home](https://github.com/tortelio/ecalendar/wiki)