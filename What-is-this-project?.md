## What is ecalendar?
* Ecalendar is a RESTful calendar server written in Erlang language.
* It has a [cowboy server (2.0)](https://github.com/ninenines/cowboy)  as it's base.
* The server uses [CalDav](https://tools.ietf.org/html/rfc4791) protocol.
* The data is stored in [iCalendar](https://tools.ietf.org/html/rfc5545) (.ics) format and uses [eics](https://github.com/tortelio/eics) as a parser to do that.
* Use [rebar3](https://www.rebar3.org/) for compiling (installing rebar3 is not necessary because it is included as an escript).

## What is it for?
Ecalendar is a calendar server that provides a shared location on the network allowing multiple users to store and edit calendaring and contact information. It is an event calendar that can be used for scheduling meetings, events, vacations or anything else.
***

[home](https://github.com/tortelio/ecalendar/wiki)