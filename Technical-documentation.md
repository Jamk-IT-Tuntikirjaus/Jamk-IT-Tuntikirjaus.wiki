In this document we have used a custom layout that is described more in [this page](Technical documentation layout)

#1. Introduction

Product is a worktime management tool. Users use it to observe and stamp the worktime.

##1.1 The purpose and coverage

The purpose for product is to replace current worktime management tool that JAMK-IT is currently using. It should be easier and less effortless to use than the current one.

Product coverage:
* desktop PC browser
* mobile phone browser

##1.2 Product and the environment

Product name is ...
Product runs on a local server and it is delivered to the customers using internet. The customers use their choice of browser to access product's website. Website has has style settings for regular PC desktop browser and mobile phone browser environments.

##1.3 Definitions, notations and abbreviations

Alphabetical order of list of words that is used in this project documentation. They may not be familiar to the intended document reader.
JAMK University of Applied Sciences

##1.4 References

Alphabetical order of list of references used in this project documentation
References include name, version, date and source.

##1.5 Document overview

* 1. Introduction
  * 1.1 The purpose and coverage
  * 1.2 Product and the environment
  * 1.3 Definitions, notations and abbreviations
  * 1.4 References
  * 1.5 Document overview
* 2. System overview
  * 2.1 Application area's description
  * 2.2 System's relation with its environment
  * 2.3 Setup-environment
  * 2.4 Software-environment
  * 2.5 Solution's essential preconditions
  * 2.6 Contracts and standards
* 3. Description of the architecture
  * 3.1 Designing principles
  * 3.2 Software architecture, modules and processes
  * 3.3 Database architecture
  * 3.4 Error and exception handling
* 4. Module/class/process descriptions
  * 4.1 Module X (of each module, an own subsection 4.i)
* 5. Prefabricated parts and special technical solutions
* 6. Abandoned implementation options
* 7. Thoughts on follow-up development
* 8. Additionally: open thoughts

![Back to beginning](#Document-overview)

#2 System overview

Product system is a collection of two servers and a browser application and they connect through internet.

##2.1 Application area's description TODO

Product is designed to be used by JAMK University of Applied Sciences lecturers.

##2.2 System's relation with its environment

System server access to lecturers ASIO website server and collect timetable data to use it as a sketch to stamp worktimes.
Main server receive's data from an external ASIO server. Main server is mainly in touch with it's users through a website that users access with a browser.

##2.3 Setup-environment TODO

Main server runs in Linux operating system and has mysql, ... installed in it. ASIO server has to exist. To use system you have to access main server with a browser, either on PC or mobile phone.

Product runs on a server. It access to a server that has set up an ASIO system to receive timetable data. Product uses that data to ask products user worktimes and helps him to mark them down with a popup dialog asking if he has done that.


##2.4 Software-environment TODO

System software runs on a server that has:
* Ubuntu 14.04 operating system
* MySQL database
* Angular 2 debugger
* Internet connection

Software access an ASIO website server and collects timetable data.


##2.5 Solution's essential preconditions

Product user client requires:
* Computer of any kind that has an operating system installed in it
* A browser application
* Internet connection
* Keyboard or other character input device like touch screen keyboard on a mobilephone
* Mouse or other navigation input device like touch screen on a mobilephone

##2.6 Contracts and standards

Method, style or something similar that is used against agreements or standards and is used in project is to be described here by name. Section 1.5 collects source in full detail.

Currently no known restrictions in project.

#3. Description of the architecture TODDOOO!!!

Most important section!!!


##3.1 Designing principles
##3.2 Software architecture, modules and processes
##3.3 Database architecture
##3.4 Error and exception handling

