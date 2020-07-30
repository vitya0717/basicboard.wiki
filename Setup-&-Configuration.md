##  Configuration

>I show you, how to setup & configure the basicboard



***

## Setup
* Download plugin from spigotmc! _**I don't published it on another site!!!**_
* Put the plugin into your plugins folder.
* Restart your server, reload not recommended, because another plugins can be buggy!
* Check plugins folder and make sure that everything is okay!
* If everything is okay, you can configure the plugin!



***
## Configuration

`If this value is 'false', then the placeholderapi placeholders isn't working, but if that 'true', you can use placeholderapi placeholders`    
![placeholderapi](https://imgur.com/pIlwor6)

BoardSettings:
  enable-board: true
  #time in second
  scoreboard-update: 2
  #You can use prefix at anywhere with {prefix} variable
  board-prefix: "&7[&aBasic&2Board&7]"

#You can disable board in a specific world!
disable-worlds:
  - 'test'
  - 'exampleworld'

#Scoreboard header
scoreboard-displayname: '&a&lBasic&2&lBoard'

#At this time you can't animate lines!
scoreboard:
  text:
    - '&f&m+------------------------+'
    - ''
    - '&2» &7Welcome, &a{player-name}'
    - '&r'
    - '&2» &7Ping: &a{player_ping}'
    - '&2» &7World: &a{player_world}'
    - '&r&r'
    - '&2» &7Online: &a{server_online}&8/&a{server_max_online}'
    - '&f&f&m+------------------------+'


