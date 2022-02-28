## Competitive Seasons
Seasons are tracked in the Seasons table of the database. A season is considered the current season if the season end date is empty. There should only be one entry in the Seasons table with no end date. Each leaderboard entry requires a season.

A season ends when a Bot Admin issues the command `newSeason`. This command requires a semester (`"SPRING"`, `"SUMMER"`, `"FALL"`) and the current year (ex: `2022`). What happens when issuing this command:
 - Records the current date and sets that as the season end date for the ending season
 - Removes all but the top 5 players on the leaderboard for the ending season
 - Adds the new season with the input and no end date

## Special Events (still WIP)
There may be times when we want to use six mans for events, such as LANs, to track results separately from the main leaderboard. Events will have two commands for starting and ending the event: `startevent` which will require a unique event name, and `endevent`.

When an event is started, the season does not end. All player stats stay and the season end date is not populated. Instead, while an event is active, all player stats are added to the leaderboard using the event name instead of the current season keys, and the leaderboard channel shows the stats for the current event.

Once the event ends, the leaderboard switches back to using the current season stats.