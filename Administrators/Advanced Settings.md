These settings are not for the normal team admin, you need to know how to edit and adjust the
files. The settings_#.php (where # is the League number) can be used to make some specific
changes to your league. Be warned this is for advanced league admins.

## Settings_#.php Setup

### Rules

The rules section of the Settings_#.php is where the default team creation rules are set.
```
// Please use the boolean values "true" and "false" wherever default values are boolean.
$rules['max_team_players'] = 16; // Default is 16.
$rules['static_rerolls_prices'] = false; // Default is "false". "true" forces re-roll prices to their un-doubled values.
$rules['player_refund'] = 0; // Player sell value percentage. Default is 0 = 0%, 0.5 = 50%, and so on.
$rules['journeymen_limit'] = 11; // Until a team can field this number of players, it may fill team positions with journeymen.
$rules['post_game_ff'] = false; // Default is false. Allows teams to buy and drop fan factor even though their first game has been played.

$rules['initial_treasury'] = 1100000; // Default is 1000000.
$rules['initial_rerolls'] = 0; // Default is 0.
$rules['initial_fan_factor'] = 0; // Default is 0.
$rules['initial_ass_coaches'] = 0; // Default is 0.
$rules['initial_cheerleaders'] = 0; // Default is 0.
// For the below limits, the following applies: -1 = unlimited. 0 = disabled.
$rules['max_rerolls'] = -1; // Default is -1.
$rules['max_fan_factor'] = 9; // Default is 9.
$rules['max_ass_coaches'] = -1; // Default is -1.
$rules['max_cheerleaders'] = -1; // Default is -1.
```

### Standings on Front Page

The standing section is where we set the length of the names and teams that is displayed in
character lenght
```
$settings['standings']['length_players'] = 30; // Number of entries on the general players standings table.
$settings['standings']['length_teams'] = 30; // Number of entries on the general teams standings table.
$settings['standings']['length_coaches'] = 30; // Number of entries on the general coaches standings table.
```

### Front page messageboard

The Message board that is displayed on the front page can also be modified. From the number of
entries to you can show Team news and Match Summaries.
```
$settings['fp_messageboard']['length'] = 10; // Number of entries on the front page message board.
$settings['fp_messageboard']['show_team_news'] = true; // Default is true. Show team news on the front page message board.
$settings['fp_messageboard']['show_match_summaries'] = true; // Default is true. Show match summaries on the front page message board.
```

### Front page boxes

The front page is broken up into two frames, the left side for the news, and right side for Stats.
The below settings define which boxes to show on the right side of the front page.

Note, every box MUST have a UNIQUE 'box_ID' number.

The box IDs are used to determine the order in which the boxes are shown on the front page.The
box with 'box_ID' = 1 is shown at the top of the page, the box with 'box_ID' = 2 is displayed
underneath it and so forth.

### Front page: tournament standings boxes

The tournament standings box will display the current leaders depending on what your House
Ranking System (HRS) is set to.
```
$settings['fp_standings'] = array(
# This will display a standings box of the top 6 teams in node (league, division or tournament) with ID = 1
array('id' => $get_prime, # Node ID
'box_ID' => 1,
// Please note: 'type' may be either one of: 'league', 'division' or 'tournament'
'type' => 'tournament', # This sets the node to be a tournament. I.e. this will make a standings box for the
tournament with ID = 1
'infocus' => true, # If true a random team from the standings will be selected and its top players displayed.

/*
The house ranking system (HRS) NUMBER to sort the table against.
Note, this is ignored for "type = tournament", since tours have an assigned HRS.
Also note that using HRSs with fields such as points (pts) for leagues/divisions standings makes no sense as
they are tournament specific fields (i.e. it makes no sense to sum the points for teams across different tours to
get the teams' "league/division points", as the points definitions for tours may vary).
*/

'HRS' => get_alt_col('tours','tour_id',$get_prime,'rs'), # Note: this must be a existing and valid HRS number
from the main settings.php file.
'title' => get_alt_col('tours','tour_id',$get_prime,'name'), # Table title
'length' => 40, # Number of entries in table

# Format: "Displayed table column name" => "OBBLM field name". For the OBBLM fields available see the
Glossary.

'fields' => array('Name' => 'name', 'PTS' => 'pts', 'TV' => 'tv', 'CAS' => 'cas', 'W' => 'won', 'L' => 'lost', 'D' =>
'draw', 'GF' => 'gf', 'GA' => 'ga',),
), 
);
```

The main things here that should be edited are the:

Infocus = true; this setting turns on and off the a team in focus below the standings

Length => 40; if you have more than forty teams this should be adjusted.

### Front page: leaders’ boxes

The leader boxes display useful stats of your league, from most casualties to Touchdowns. These
settings are for the entire league.
```
$settings['fp_leaders'] = array(
    # Please note: You can NOT make expressions out of leader fields e.g.: 'field' => 'cas+td'
    # This will display a 'most CAS' player leaders box for the node (league, division or tournament) with ID = 1
    array(
        'id' => get_alt_col('tours','tour_id',$get_prime,'f_did'), # Node ID
        'box_ID' => 3,
        // Please note: 'type' may be either one of: 'league', 'division' or 'tournament'
        'type' => 'division', # This sets the node to be a tournament. I.e. this will make a leaders box for the tournament with ID = 1
        'title' => 'Most Individual Casualties (Division)', # Table title
        'field' => 'cas', # For the OBBLM fields available see http://nicholasmr.dk/obblmwiki/index.php?title=Customization
        'length' => 5, # Number of entries in table
        'show_team' => true, # Show player's team name?
    ),
```

The fourth box on the right-hand side is for TDs
```
# This will display a 'most TD' player leaders box for the node (league, division or tournament) with ID = 2
array(
    'id' => get_alt_col('tours','tour_id',$get_prime,'f_did'), # Node ID
    'box_ID' => 4,
    // Please note: 'type' may be either one of: 'league', 'division' or 'tournament'
    'type' => 'division', # This sets the node to be a tournament. I.e. this will make a leaders box for the  tournament with ID = 1
    'title' => 'Most Individual Touchdowns (Division)', # Table title
    'field' => 'td', # For the OBBLM fields available see http://nicholasmr.dk/obblmwiki/index.php?title=Customization
    'length' => 5, # Number of entries in table
    'show_team' => true, # Show player's team name?
),
```

### Front page: event boxes

The event boxes also display on the right-hand side. These can display which players have recently
received skills, recent deaths, etc. It is possible to have more than these boxes, you can add a new
box by coping the code, from the array down, changing the node number (after all two boxes wont
display on top of each other) and what content you want to display from:

* dead - recent dead players
* sold - recent sold players
* hired - recent hired players
* skills - recent player skill picks

Below are the default boxes.
```
$settings['fp_events'] = array(
    /*
    Event boxes can show for any league, division or tournament the following:
    dead - recent dead players
    sold - recent sold players
    hired - recent hired players
    skills - recent player skill picks
    */
    array(
        'id' => $get_lid, # Node ID
        'box_ID' => 5,
        // Please note: 'type' may be either one of: 'league', 'division' or 'tournament'
        'type' => 'league', # This sets the node to be a tournament. I.e. this will make an event box for the tournament with ID = 1
        'title' => 'Latest Dead Players (League)', # Table title
        'content' => 'dead', # Event type
        'length' => 5, # Number of entries in table
    ),

    array(
        'id' => $get_lid, # Node ID
        'box_ID' => 6,
        // Please note: 'type' may be either one of: 'league', 'division' or 'tournament'
        'type' => 'league', # This sets the node to be a tournament. I.e. this will make an event box for the tournament with ID = 1
        'title' => 'Latest Skills (League)', # Table title
        'content' => 'skills', # Event type 
        'length' => 5, # Number of entries in table
    ),
);
```