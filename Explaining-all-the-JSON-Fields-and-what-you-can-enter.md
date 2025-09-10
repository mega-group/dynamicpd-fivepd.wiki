`version` = The current version of your callout **This isn't required**

`updateURL` = The updater will make a request to this URL to get the version of the callout. This is best used with a github raw url with a file that contains `version = "0.1.1"` (or whatever version you would like to use)

`shortName` = The callout name this will be displayed in the callout box

`description` = The description of the callout

`responseCode` = The response code | Accepted values: 1, 2, and 3

`weapon` = The weapon the suspect will have **THIS IS OPTIONAL and only use if NOT using the Suspects array**

`pedModel` = The model of the suspect **and only use if NOT using the Suspects array**

`behavior` = The behavior the suspect will have **only use if NOT using the Suspects array**

`vehicleModel` = The vehicle the suspect will be driving **THIS IS OPTIONAL and only use if NOT using the Suspects array**

`heading` = The rotation of the suspect or their vehicle **only use if NOT using the Suspects array**

`autoEnd` = If you want the callout to autoEnd if the suspect is dead or arrested **THIS IS OPTIONAL** | Accepted values: true/false

`startDistance` = The distance the player needs to be to trigger the callout to start

`debug` = If you want debug logs **THIS IS OPTIONAL AND NOT RECOMMENDED TO USE UNLESS YOU HAVE ISSUES** | Accepted values: true/false

## Suspects Array
`pedModel` = The model of the suspect | Accepted values: random or a valid ped

`weapon` = The weapon the suspect will have **THIS IS OPTIONAL**

`vehicleModel` = The vehicle the suspect will drive **THIS IS OPTIONAL**

`behavior` = The type of behavior applied to the suspect

`pursuit` = If we should trigger pursuit behavior with FivePD **THIS IS OPTIONAL** | Accepted values: true/false

`vehicleId` = Set a unique vehicleId so you can place other suspects in that vehicle **THIS IS OPTIONAL**

`seatIndex` = The seat the suspect should sit in | See seat index explanation for values

`excludeFromTrafficStop` = If the suspect vehicle can be pulled over or not **THIS IS OPTIONAL** | Accepted values: true/false

`questions` _ARRAY_ = Questions you add here are displayed in the Callout Questions menu of FivePD **THIS IS OPTIONAL** you may add as many in the array as you want | See questions array explanation for more information

`vehicleData` _ARRAY_ = The data set on the suspect vehicle if you provided one | See vehicleData array explanation for more information

# Types of suspect behaviors and their descriptions



# seatIndex explanation

# THIS WILL BE FINISHED SOON