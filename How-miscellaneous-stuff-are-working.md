There are 5 mains services:
* "places" to autocomplete user input
* "journeys" to compute multi-modal trip
* "PTref" to easily explore public transport data
* "route_schedules" or "stop_schedules" to print time tables 
* "departures" or "arrival" in order not to miss your next bus
* "traffic_reports" to expose the main perturbations or important messages

And some sexy other things such as "isochrones".

# places
This service is based on a [3-grams algorithm](http://en.wikipedia.org/wiki/N-gram).
Here is the different phases of searching

1. init
2. ghost word management (such as "in", "the", "on"...)
3. alias management
4. house number management
5. 3-grams on words that remain

More information at [autocomplete RFC](https://github.com/CanalTP/navitia/blob/dev/documentation/rfc/autocomplete.md)

TODO: filters and sort

# journeys

Journeys are multi-modal and can take into account many algorithms as describe [here](https://github.com/CanalTP/navitia/blob/dev/documentation/rfc/distributed.md)

The PT (public transport) algorithm has to be Kraken, which is based on Raptor. But with lots of enhancements which are described in the [RFC](https://github.com/CanalTP/navitia/blob/dev/documentation/rfc/doc-routing-algorithm.md).

Some ride sharing stuff can be find [here](https://github.com/CanalTP/navitia/blob/dev/documentation/rfc/ridesharing.md)

# route_schedules and stop_schedules

[Sorting the vehicles in a time table](Sorting-the-vehicles-in-a-time-table)
[Sorting the vehicles in a route schedule](https://github.com/CanalTP/navitia/blob/dev/documentation/rfc/sorting_vehicles_route_schedules.md)

# departures and arrivals

# disruptions
Please read the [RFC](https://github.com/CanalTP/navitia/blob/dev/documentation/rfc/disruptions_periods.md)

Some extra information on "line section" disruption [here](https://github.com/CanalTP/navitia/blob/dev/documentation/rfc/line_sections.md)

# exploring data

https://github.com/CanalTP/navitia/blob/dev/documentation/rfc/ptref_grammar.md