Use cases that have come up from now in a nondefinitive arrangement

# Use Cases

[Example use case](Example-use-case)

###Lecturer

* [1. Record working hours](#1-record-working-hours)
* [2. View work done](#2-view-work-done)
* [3. Set required working hours](#3-set-required-working-hours)
* [4. Edit record](#4-edit-record)

###Head of Teaching

* [1. View summary](#1-view-summary)

###System administrator

* [1. Edit user groups](#1-edit-user-groups)
* [2. View changelogs](#2-view-changelogs)
* [3. Edit configurations](#3-edit-configurations)
* [4. Full control](#4-full-control)

<hr>

## Lecturer

![Lecturer use cases](https://github.com/Jamk-IT-Tuntikirjaus/Jamk-IT-Tuntikirjaus/blob/master/images/Lecturer.PNG)

### 1. Record working hours 

 As a lecturer, I want to keep track of my working  hours. 

### 2. View work done 
As a lecturer, I want to see made working hours. 

### 3. Set required working hours

As a lecturer, I want to set required working hours so I can see the progress in assingment.

#### Diagram

Actor: Lecturer
---> Set requirement for working hours
---> See working hours and required hours
---> See difference of working hours and required working hours

#### Author Juha-Matti Kokkonen

* 26.10.2016 / V 0.1
* Process: Set required working hour for assingment

#### Requirement

* Lecturer (L) is logged in

#### Use case description

* L views working hours of assingment, only seeing his current working hours in diagram
* L inputs required working hours to program
* L can now see in view current working hours and required working hours in simple diagram

######## Blueprint diagram

#### Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Program doesn't accept required workhour | Notify system administrator for bug |
| Ex2 | Program got a wrong required workhour | Input new working hour |
| Ex3 | Program doesn't show diagram as it should | Notify system administrator for bug |

#### End result

L has successfully inputted required working hour.

#### Use frequency

L inputs required working hour once and then doesn't use it.



### 4. Edit record

As a lecturer, I want to edit working hours record, because I missplaced information there.

#### Diagram

Actor: Lecturer
---> See working hours
---> Notice a record with wrong information
---> Edit record to correct information

#### Author Juha-Matti Kokkonen

* 26.10.2016 / V 0.1
* Process: Edit incorrect working hours record

#### Requirement

* Lecturer (L) is logged in

#### Use case description

* L views working hours and detects incorrect record
* L edits that record

######## Blueprint diagram

#### Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Notices record is correct when editing | Notify system administrator about bug |
| Ex2 | Edit record doesn't save new data | Notify system administrator about bug |
| Ex3 | Old record stays the same and new record pop ups | Notify system administrator about bug |
| Ex4 | Working hours view doesn't update | Notify system administrator about bug |

#### End result

L has successfully edited a working hours record.

#### Use frequency

Everytime L submits incorrect working hours record

<hr>

## Head of Teaching

### 1. View summary
As a head of teaching i check that everyone has done their hours.

#### Diagram 



![Diagram](https://github.com/Jamk-IT-Tuntikirjaus/Jamk-IT-Tuntikirjaus/blob/master/images/HOT.PNG)


Actor:Head of teaching

#### Author Simo Salonen

* 26.10.2016 / V 0.1

#### Pre information

* Head of teaching (HOT) uses user interface

#### Use case description

* HOT checks own hours
* HOT checks lecturers hours
* HOT checks if someone is sick, and calls help

#### Exceptions
|Code | Name | What to do|
| :--: | :--: | :--: |
|Ex1 | Service is down | Call administrator 

#### End result

Everyones situation is checked and updated.

#### Use frequency

Every day when there is lessons

<hr>

## System administrator

### 1. Edit user groups
As a system administror i check user groups are safe.

#### Diagram
![](https://github.com/Jamk-IT-Tuntikirjaus/Jamk-IT-Tuntikirjaus/blob/master/images/EUG.PNG)

Actor:System administrator

#### Author Simo Salonen

* 26.10.2016 / V 0.1

#### Pre information

* System administrator (SA) is logged in and has rights to edit user groups

#### Use case description

* SA Groups can be like "games" or servers.
* SA cheks that there is no criminals.
* SA gives rights for everyone, which are truly needed.
* If password or username is forgotten, SA helps

#### Exceptions
|Code | Name | What to do
| :--: | :--: | :--: |
Ex1 | Service is down | Call programmer which knows error

#### End result

Everything is safe and world is saved.

#### Use frequency

When user groups changed and sometimes check that program works and there is no criminals.

### 2. View changelogs

As a system administrator I want to view change logs to detect unusual activity in system

#### Diagram

![Diagram](https://github.com/Jamk-IT-Tuntikirjaus/Jamk-IT-Tuntikirjaus/blob/master/images/kaavio.png)

Actor: System administrator

#### Author Lauri Mäkinen

* 24.10.2016 / V 0.1  
* Process: View changelogs		

#### Pre information

* System administrator (SA) is logged in

#### Use case description

* SA browses to logs tab
* SA selects which log to view
* SA views changelog

######## Blueprint diagram

#### Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Reboot the service |
| Ex2 | Changelog file is corrupted | Cry a bit and then make backup system |

#### End result

SA has successfully viewed changelogs

#### Use frequency

SA views logs daily or weekly

<hr>

### 3. Edit configurations

As a System Admin, I need to be able to edit system configurations.

#### Diagram

![Configuration UML](https://github.com/Jamk-IT-Tuntikirjaus/Jamk-IT-Tuntikirjaus/blob/master/images/Sys_Admin_Configs.png)

Actor: system administrator

#### Author Eetu Manninen

* 12.10.2016 / V 0.1

#### Pre information

* System admin is logged in and is using supported browser.

#### Use case description

* System admin logs into the website.
* System admin opens the configuration tab.
* System admin chooses a setting and gets more detailed view of the available settings.

#### Blueprint diagram

#### Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Call the office installer |

#### End result

Sys Admin has successfully edited a setting.

#### Use frequency

Whenever settings need to be changed or new users to be created.

<hr>

### 4. Full control

As a System Admin, I need to have full control of the whole system.

#### Diagram

![Configuration UML](https://github.com/Jamk-IT-Tuntikirjaus/Jamk-IT-Tuntikirjaus/blob/master/images/Sys_Admin_Full_Control.png)

Actor: system administrator

#### Author Eetu Manninen

* 12.10.2016 / V 0.1

#### Pre information

* System admin is logged in and is using supported browser.

#### Use case description

* System admin logs into the website.
* System admin chooses any tab he wishes.
* System admin makes changes that he deems necessary.

#### Blueprint diagram

#### Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Check what is wrong |
| Ex1 | Db is corrupted | Get the backup db   |

#### End result

Sys Admin has successfully done what he willed.

#### Use frequency

Whenever system admin needs to perform an operation requiring highest clearance level.