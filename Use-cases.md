Use cases that have come up from now in a nondefinitive arrangement

# Use Cases

Lecturer logs in to the program. He wants to record this weeks work hours. He selects the courses and (checks the ones he kept). He clicks save. 
Then he notices that he made a mistake. He then edits the choices so that they are correct and saves again. 

[Example use case](#example-use-case)  

<hr>

# Example use case 

As a field installer I need to be able to receive work assignments from the office installer.

## Diagram

http://yuml.me/047b7859

Actor: field installer

## Author Ruben Laube-Pohto

* 23.5.2016 / V 0.1  
* Process: Meter installation		

## Pre information

* At this point we have identified users and made user stories for them. Those user stories were used to make user case examples. 


## Use case description

* Field installer logs into Instapp.
* Field installer opens a list of tasks.
* Field installer selects a task, gets more detailed view of the task and accepts it.

##Blueprint diagram

![Blueprint of the use case](images/Service_Blueprints/Use_Cases/Service_Blueprint_Field_Installer_1_transparent.png)


## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Call the office installer |

## End result

Field installer has successfully received the open work assignments.

## Use frequency

Whenever new meters need to be added.

<hr>


## Lecturer

### 1. Record working hours - Elli

* use case
  * huh

### 2. View work done - Elli

### 3. Set required working hours - JM

### 4. Edit record - JM

## Head of Teaching

### 1. View summary - Simo

## System administrator

### 1. Edit user groups - Simo

### 2. View changelogs - Lauri

### 3. Edit configurations

As a System Admin, I need to be able to edit system configurations.

### Diagram

![Configuration UML](http://student.labranet.jamk.fi/~H3667/Sys_Admin_Configs.png)

Actor: system administrator

### Author Eetu Manninen

* 12.10.2016 / V 0.1

### Pre information

* System admin is logged in and is using supported browser.

### Use case description

* System admin logs into the website.
* System admin opens the configuration tab.
* System admin chooses a setting and gets more detailed view of the available settings.

### Blueprint diagram

![Blueprint of the use case](images/Service_Blueprints/Use_Cases/Service_Blueprint_Field_Installer_1_transparent.png)


### Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Call the office installer |

### End result

Sys Admin has successfully edited a setting.

## Use frequency

Whenever settings need to be changed or new users to be created.

### 4. Full control - Eetu