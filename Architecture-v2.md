# Navitia Architecture

![navitia's simplified architecture](images/archi-v2.png)

The full version:
![navitia's architecture](images/archi-full.png)


# Overview
Navitia is made up multiple components, some are in this repository, some are in others.
In this repository we have core services of navitia:

  - Kraken
  - Jormungandr
  - ED
  - Tyr

    The others services are:

  - [Mimirsbrunn](https://github.com/CanalTP/mimirsbrunn)
  - [Chaos](https://github.com/CanalTP/chaos)
  - [Kronos](https://github.com/CanalTP/kronos)
  - [Kirin](https://github.com/CanalTP/kirin)
  - [Statitics logger](https://github.com/CanalTP/navitia-stat-logger) and [analyzer](https://github.com/CanalTP/spark-stat-analyzer)
  - [valhalla](https://github.com/valhalla/valhalla/) and our declinaison of it:
      [asgard](https://github.com/canaltp/asgard)


## Tyr
Tyr is the webservice used as backoffice for navitia, it handle a lot of thing.
It is not maid to be exposed on internet as their is no authentication on it.

It main features are:

  - Users registration
  - Coverages configuration
  - Managing data integration

## ED
ED is the Data integration subsystem, while Tyr manage the data integration, ED is responsible of doing it.
ED is composed of two databases and a few binaries.

The two database use [PosgtreSQL](https://www.postgresql.org/) with the [PostGIS extension](http://postgis.net/).
The `cities` database only contains administrative regions (mostly cities) of the area covered by the services.
There is one `ED` database per navitia's coverage , it contains all theorical data for it:

 - Public transport topology and schedules
 - Geographical data for the coverage such as administrative regions, ways and POIs.

The main binaries are:

 - cities: read an osm.pbf file to fill the cities database
 - fusio2ed: read a NTFS to fill the ED database
 - gtfs2ed: read a gtfs to fill the ED database
 - osm2ed: read a osm.pbf to fill the ED database
 - ed2nav: read the ED and cities database to build a data.nav.lz4 that will be read by kraken

These binaries are executed by tyr, and as such must be installed in the PATH of the user executing tyr-worker

## Kraken
Kraken is the core of the system. It is responsible of the data of a coverage.
Kraken provide these functionalities:

 - journey planning for public transport and street network
 - autocompletion
 - schedules
 - data referential
 - disruptions

## Jormungandr
Jormungandr is the front web services, it provides every functionalities of Navitia to the outside world.
It handle authentication, authorisation and other boring stuff.
It have to choose the best backend for every call, in most case there is only one: kraken.

