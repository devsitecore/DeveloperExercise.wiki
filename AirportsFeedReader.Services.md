This project contains the implementation for services contracts define in the [AirportsFeedReader.Foundation](https://github.com/devsitecore/DeveloperExercise/wiki/AirportsFeedReader.Foundation) project.

## Repositories
Main purpose of the repository is to have minimum code on the consumer side (e.g. controllers or other apps). This can also help to directly test the functionality without considering the implementation details of the consumer.

### AirportRepository 
This is a repository class implementation for the functions related to Airports listing.

* `IList<Airport> GetAirports()`
Returns list of airports

* `DistanceResult CalculateDistance(string source, string destination)`
Calculates distance between two IATA codes.

### CountryRepository 
* `IList<Country> GetCountries()`
Returns list of countries

## Services
This section contains the core functional parts.

### Cache Related
#### `CacheHandler`
This is cache handler class implementation, core logic to return cache data and expire cache if time-outs is part of this class. 

### Feed Readers
#### `HttpFeedReader`
It reads we URL and returns the filtered feed result, filtration is done by implementation of IFilterFeedResult

#### `FileFeedReader`
It reads a local file and returns the filtered feed result, filtration is done by implementation of IFilterFeedResult

#### `FilterFeedResult`
Once feed data is read from http, filtration functionality is done by this implementation. For airports feed, it will retain only airports in Europe.

#### `FilterCountriesFeedResult`
This is similar filter implementation for countries. As we are showing Europe airports, we will only retain countries in Europe region.
