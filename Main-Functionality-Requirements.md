# Main Functionality Requirements

## The Queue
 * A user can join the queue for 60 minutes if they are not in an active match.
 * A user can leave the queue at any time as long as the queue has not "popped."
 * Once a queue reaches 6 players anyone in the queue can choose for teams to be randomized or allow captains to pick. The queue is then considered "popped."
   * Up for consideration: Should choosing random/captains also be a majority vote?

## Random
 * All 6 players are randomly assigned to both teams.
   * Optionally: Assign teams so that the MMR difference between the two teams is as close to 0 as possible.
 * Teams are now set and an active match is now created with the set teams and the queue is cleared.

## Captains
 * When Captains are selected, the top two rated players based on MMR in the queue are chosen as the captains.
 * Blue team captain will pick first and select one player.
 * Orange team captain will then pick two players. Both players must not already be on a team.
 * The remaining player is automatically assigned to the Blue team.
 * Teams are now set and an active match is now created with the set teams and the queue is cleared.

## Stale Queue Timer
 * After a player has been in the queue for 60 they are automatically removed from the queue.
 * A player can reset their queue time by joining the queue while already in the queue.

## Broken Queue
 * Once an active match is created it needs to either be reported or broken.
 * The act of breaking an active match is called "broken queue."
 * A majority of players (4 given a 6 player queue) must vote for the match to be broken.
 * Once broken the match is discarded.

## Reporting Matches
 * Once an active match is created it needs to either be reported or broken.
 * To report a match, one player from both teams must report the same team as the winner.
 * The way this works is that there is a "report" and a "confirm."
   * Report: no team currently reported as the winner or the team reported is different than what is currently reported.
   * Confirm: the team reported matches the team that is currently reported and the reporter is on the opposite team of the player who "reported" the match.
 * Once the match has been "confirmed":
   * The MMR gained/lost for each team is calculated.
   * The leaderboard entry for each player for the current season is then updated with their new MMR, win total, and loss total.
   * The active match is removed.