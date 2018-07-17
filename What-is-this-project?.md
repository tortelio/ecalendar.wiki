## What is ecalendar?
* Ecalendar is a calendar server written in Erlang language.
* It has a [cowboy server](https://github.com/ninenines/cowboy) as it's base.
* The server uses [CalDav](https://tools.ietf.org/html/rfc4791) protocol.
* The data is stored in [iCalendar](https://tools.ietf.org/html/rfc5545) (.ics) format and uses [eics](https://github.com/tortelio/eics) as a parser to do that.
* Use [rebar3](https://www.rebar3.org/) for compiling (installing rebar3 is not necessary because it is included as an escript).


***

[home](https://github.com/tortelio/ecalendar/wiki)