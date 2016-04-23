# steamcompanion-join
Useful tool to auto-join on giveways from <https://steamcompanion.com/gifts/>

## How to use
Just run `steamcompanion-join`   
     This should use your cookies from Google Chrome/Chromium to sign-in.     
     It's easy.    
     If you don't use Google Chrome/Chromium, see **Configuration** session below.

## Configuration
Base configuration (ALL is set automagically, change at your own risk):

```
[Config]

# Type for list search, it's optional, multiple items possible.
typeList = main, wishlist, single, raffle, <game name>

# Set timers to wait points arrival
minTime = 7000
maxTime = 7300

# Chrome/Chromium profile to catch cookies from 
# (can be Default, Profile 1, Profile 2...)
chromeProfile = Default

[Cookies]

usert = XXXXXXXXXXXXXXXXXX
userc = XXXXXXXXXXXXXXXXXX
userid = XXXXXXXXXXXXXXXXXX
PHPSESSID = XXXXXXXXXXXXXXXXXXXXXXXX

[Debug]

# Boolean
IntegrityCheck = False
DryRun = False
```