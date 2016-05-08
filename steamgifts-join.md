# steamgifts-join
Useful tool for auto-join giveways on <https://www.steamgifts.com/>

## How to use
Just run `steamgifts-join`   
     This should use your cookies from Google Chrome/Chromium to sign-in.     
     It's easy.    
     If you don't use Google Chrome/Chromium, see **Configuration** session below.

## Configuration
Base configuration (ALL is set automagically, change at your own risk):

```
[Config]

# Type for list search, it's optional, multiple items possible.
typeList = main, wishlist, new, <game name>

# Enter sponsored giveaways (boolean)
DeveloperGiveaways = True

# Set timers to wait points arrival
minTime = 7000
maxTime = 7300

# Chrome/Chromium profile to catch cookies from 
# (can be Default, Profile 1, Profile 2...)
chromeProfile = Default

[Cookies]

PHPSESSID = XXXXXXXXXXXXXXXXXXXXXXXX

[Debug]

# Verbose level in the logfile
# (can be critical,error,info,warning,verbose,debug,trace)
logFileLevel = verbose

# Boolean
DryRun = False
```