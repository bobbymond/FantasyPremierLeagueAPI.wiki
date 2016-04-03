Use this API to access data from http://www.fantasyfootballscout.co.uk/.

## Constructor
 * `FantasyScoutApi(ILogger logger)`
   * logger - An instance of ILogger.  Use Helpers.Logger.ConsoleLogger if you don't want to roll your own.

## Methods

* `Dictionary<IClub, IEnumerable<string>> GetNextWeekStartingElevenByTeam()`
  * Returns a Dictionary mapping Club -> Set of player names
* `Dictionary<IClub, Dictionary<string, DateTime>> GetExpectedReturnDatesByTeam()`
  * Returns a Dictionary mapping Club -> [Dictionary mapping player name -> expected return date], for all unavailable players