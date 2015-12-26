### Pre-requisites

* You will need a username and password for the game site to use any of the methods
* You need to install NuGet for 3rd party packages: http://nuget.codeplex.com/

### NuGet Package
* Install FantasyPremierLeagueApi.Api via Nuget: https://www.nuget.org/packages/FantasyPremierLeagueApi.Api/
* Optionally, In Visual Studio, you should enable "Allow NuGet to download missing packages during build". See http://docs.nuget.org/docs/workflows/using-nuget-without-committing-packages

### Getting started with the API

* There are actually two APIs:
 1. Api.FantasyPremierLeagueApi (to access data from http://fantasy.premierleague.com/)
 1. Api.FantasyScoutApi (to access player availability/selection data from http://www.fantasyfootballscout.co.uk/)
* All API methods are accessed via FantasyPremierLeagueApi.Api.FantasyPremierLeagueApi or FantasyPremierLeagueApi.Api.FantasyScoutApi
* The FantasyPremierLeagueApi constructor requires username and password and optional ILogger object (defaults to outputting to console)
* All API methods are public members of FantasyPremierLeagueApi.Api.FantasyPremierLeagueApi
* The FantasyPremierLeagueApi.Model namespace/project contains all model classes