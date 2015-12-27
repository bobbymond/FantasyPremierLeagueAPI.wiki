### Pre-requisites

* You will need a username and password for the game site to use any of the methods
* You need to install NuGet for 3rd party packages: http://nuget.codeplex.com/

### NuGet Package
* Install FantasyPremierLeagueApi.Api via Nuget: https://www.nuget.org/packages/FantasyPremierLeagueApi.Api/
* Optionally, In Visual Studio, you should enable "Allow NuGet to download missing packages during build". See http://docs.nuget.org/docs/workflows/using-nuget-without-committing-packages

### Getting started with the API

* All methods are accessed via one of two APIs:
 1. [Api.FantasyPremierLeagueApi](Api.FantasyPremierLeagueApi-v1.0)
    * Use this to access data from http://fantasy.premierleague.com 
    * This requires a username and password for the site
 1. [Api.FantasyScoutApi](Api.FantasyScoutApi-v1.0)
   * Use this to access player availability/selection data from http://www.fantasyfootballscout.co.uk/
* The FantasyPremierLeagueApi.Model namespace contains all model classes