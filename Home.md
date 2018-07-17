# Welcome to the ecalendar wiki
## What is ecalendar?
* Ecalendar is a calendar server written in Erlang language.
* It has a [cowboy server](https://github.com/ninenines/cowboy) as it's base.
* The server stores the data in iCalendar (.ics) format and uses [eics](https://github.com/tortelio/eics) as a parser to do that.
* Use [rebar3](https://www.rebar3.org/) for compiling (installing rebar3 is not necessary because it is included as an escript).

## Installation Guide
1. Install Erlang as you usually would. If help is needed visit the [official Erlang website](https://www.erlang.org/). There you can find a guide for installation.
1. Clone the repository to your computer using shell:
   - ``` $ git clone https://github.com/tortelio/ecalendar ```
1. Go into the directory:
   - ``` $ cd ecalendar/```
1. Use rebar3 to compile and run:
   - ``` $ ./rebar3 shell```
