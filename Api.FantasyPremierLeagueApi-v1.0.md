Use this API to access data from http://fantasy.premierleague.com/.

## Constructor
 * `FantasyPremierLeagueApi(string username, string password)`
   * Params: username and password for http://fantasy.premierleague.com/

## Methods

* `int GetGameweekNumber()`
  * Returns the current gameweek as defined by Fantasy Premier League
* `Dictionary<IClub, ClubSeasonPerformance> GetClubSeasonPerformances(String season)`
  * Returns a map of club to their league performance for the specified season
  * Params:
     * season - A string in the form "2012-2013" 
* `IEnumerable<Player> GetAllPlayers()`
  * Returns all stats for this season per player
* `Player GetPlayer(System.Int32 id)`
  * Returns a single player's stats
  * Params:
    * id - The player id (int)
* `Dictionary<Player, int> GetMySquad()`
  * Returns a dictionary mapping 15 player stat objects to sale values (in £100,000's), representing the currently selected team of the logged-on user.
* `decimal GetRemainingBudget()`
  * Returns the amount of money currently available for transfers in £ millions.