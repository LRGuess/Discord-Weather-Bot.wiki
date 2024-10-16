# Error Codes
On occasion, errors may pop up when using the weatherbot. Here is a full list of possible errors, their rarity, and an explanation!

There are 4 types of errors, **Command Errors**, **External errors**, **Database Errors**, and finally **Usage Errors**. They are gone through detail in each section!

## Command Errors
![Static Badge](https://img.shields.io/badge/Rare-9300ad?style=for-the-badge)

These Errors are uncommon errors that may occur when attempting to use a command. They usually occur when the OpenWeathermapAPI response does not return a successful (200) header, and therefore is probably not a problem with the bot and likely not caused by the user.
If any of these errors occur please join the [discord](https://discord.gg/ZxgqU6MhTT) and create a bug report.

### - 101
Error Fetching the weather using `/weather`
This error can occur when the API response is not 200 and therefore the bot cannot provide the weather for that location. 

### - 102
Error fetching the 5 day 3 hour forecast using `/forecast`
This error can occur when the API response is not 200 and therefore the bot cannot provide the 5 day 3 hour forecast for that location. 

### - 103
Error fetching the 16 day forecast using `/16dayforecast`
This error can occur when the API response is not 200 and therefore the bot cannot provide the 16 day forecast for that location. 

### - 104
Error fetching the air quality using `/airquality`
This error can occur when the API response is not 200 and therefore the bot cannot provide the air quality for that location. 
Keep in mind this command uses a different API URL and is usually isolated from the other commands

### - 105
Error fetching any wind information using `/wind`
This error can occur when the API response is not 200 and therefore the bot cannot provide the wind information for that location.

### - 106
Error fetching humidity information using `/humidity`
This error can occur when the API response is not 200 and therefore the bot cannot provide the humidity information for that location.

### - 107
Error fetching sun times information using `/suntimes`
This error can occur when the API response is not 200 and therefore the bot cannot provide the sunrise/sunset times for that location.

### - 108
Error fetching weather alerts using `/alerts`
This error can occur when the API response is not 200 and therefore the bot cannot provide weather alerts for that location.

### - 109
Error fetching weather information during a daily updates cycle
This error can occur when the API response is not 200 and therefore the bot cannot provide the weather for the user's default location during the daily updates trigger. 

### - 110
Error fetching weather information for the `/weatherblob` command
This error can occur when the API response is not 200 and therefore the bot cannot provide the needed weather info for that location. 

### - 111
Error fetching 30 day forecast for the `/30dayforecast` command
This error can occur when the API response is not 200 and therefore the bot cannot provide the 30 day forecast for that location. 


## External Errors 
![Static Badge](https://img.shields.io/badge/Common-27c700?style=for-the-badge)

These errors are caused by the parameters the user has passed into the command arguments. If you get one of these errors, re-check what you have typed and make sure it works with the command!

### - 201
No accessible location
This is the most common of all errors, it means that the user has not provided a location argument when using that command and that they have no default command set.

**Fix** -- Set a default location with `/setlocation` or pass a location into the optional parameter when running the command

### - 202
Geocoding Input Error
This is usually caused when the location passed in the command, or default location is not a recognized place. Ex: `Calgary` is a place but `fasjkdfhjshdfkh` is not.

**Fix** -- Use a valid location!

### - 203
Invalid time format
This is caused when an invalid time format is passed into the `/dailyupdates [Time][AM/PM][Timezone]` command.

**Fix** -- Set a time in the Time field using HH:MM format and choose AM or PM. Ex: `/dailyupdates 8:05 am UTC`

### - 204
Invalid Timezone
This is caused when an invalid timezone is passed into the `/dailyupdates [Time][AM/PM][Timezone]` command.

*Fix** -- Set a recognized timezone when using the command. Please select one from the list provided when using the command to ensure it works. Ex: `/dailyupdates 8:05 am UTC`

### - 205
Invalid Unit
This can be triggered when an invalid unit is passed into the `setunit [Unit]` command.

**Fix** -- Enter C or F when using the command! Ex: `/setunit C`

### - 206
Invalid format
This is caused when an invalid format is passed into the `format [format]` command. 

**Fix** -- Enter embed or plan when running the command. Ex: `/format embed`

## Database errors
![Static Badge](https://img.shields.io/badge/Legendairy-dbdb00?style=for-the-badge)

All but one of these errors are almost impossible to trigger, caused by errors in the data storage system. 

### - 301
![Static Badge](https://img.shields.io/badge/Common-27c700?style=plastic)

No Daily Updates exist

This is caused when you run `disableupdates` without having set a daily update in the first place

### - 302
![Static Badge](https://img.shields.io/badge/Legendairy-dbdb00?style=plastic)

JSON file not found

This is an almost impossible error, signifying that the Database does not exist. This error is usually thrown when I am maintaining the bot, but should never occur.

### - 303
![Static Badge](https://img.shields.io/badge/Legendairy-dbdb00?style=plastic)

Error Decoding JSON

This is an almost impossible error, signifying that the bot cannot read the info in the database. This error is usually thrown when I am maintaining the bot, but should never occur.

## User related Errors
![Static Badge](https://img.shields.io/badge/Uncommon-005fdb?style=for-the-badge)

This