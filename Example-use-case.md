
### Example use case 
As a system administrator I want to view change logs to detect unusual activity in system

#### Diagram

[](https://github.com/Jamk-IT-Tuntikirjaus/Jamk-IT-Tuntikirjaus/blob/master/images/kaavio.png)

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
