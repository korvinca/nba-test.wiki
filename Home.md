# NBA stats search

## Overview

This application should be an interactive command line utility. You can write your utility in
whatever language you prefer. The csv given is the statistics that happened on a particular day.
This assignment should be considered as a representation of how you write production tools.
Though we don’t specify a particular style, please use your best judgement. If you have any
questions, please feel free to ask.


## Requirements


#### You will be given a csv that you must load at run time. The csv should be accepted as an
argument.


Ex. ./test -f nba.csv
Your script must now give options for a user to choose from the following.

### Note: Feel free to organize and implement these options however you think works best.
### Note2: ‘***STATS***’ shouldn’t do anything
Options:
* “List of Players”
* “List of Teams”
* “Player stats”
* “Add player”
* “Team”
* ***STATS***
* “FT”
* “Min”
* “BL”
* “3P”
* “Tot”
* “FG”
* “3PA”
* “DR”
* “OR”
* “TO”
* “PF”
* “PTS”
* “FGA”
* “A”
* “ST”
* “Quit”

### If user chooses : “List of Players”
Output: All players names from “FULL PLAYER NAME”

Ex.
* Jason Maxiell
* Maurice Harkless
* Nikola Vucevic
* Arron Afflalo


### If user chooses: “List of Teams”
Output: List of unique names of teams

Feel free to pick one style or the other for this next option


### If user chooses: “Player stats”
Input from user: <Player name>

Output: <Player Name> <FT> <Min> <BL> <3P> <Tot> <FG> <3PA> <DR> <OR> <TO> <PF>
<PTS> <FGA> <A> <ST>

Alternatively
Input from user: <Player name> <stat>
EX. input: Happy Guy FT
EX. output: Happy Guy FT: 5


### If user chooses: “Add player”
Input from user:

“<Player Name> <FT> <Min> <BL> <3P> <Tot> <FG> <3PA> <DR> <OR> <TO> <PF> <PTS>
<FGA> <A> <ST>”


### If user chooses: “Team”

Input from user: <team name>

Output: List of users who are on the team

### If user chooses: “FT” # or any one of the stats (FT, Min, BL, 3P, Tot, FG, 3PA, DR, OR, TO,
PF. PTS, FGA, A, ST)

Input from user: Max || Min || Avg || Median

EX. input: Avg

EX. output: 4.4

Your application should continue prompting for user input unless the user specifies QUIT from
the options. Once a full command is finished, you will then restart at the beginning (without
deleting any added data).
