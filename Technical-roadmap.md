This is list of thing that we might to do in the future. Order isn't significant:

  - migrate to cosmogony
  - removing of marshall in jormun
  - use an api manager to handle authentication, quota and ratelimiting
  - Finish migration to gormungandr/schedules
  - migrate to Go or python 3 (probably with pypy and/or custom serializer)
  - use GRPC in place of zmq, or more realistically improve our protocol to handle dead connection
  - overhaul of kraken to reduce integration time of realtime
  - centralize configuration of coverage and make it updatable without restart
  - overhaul of deployment
  - mem leak in kraken
  - move connectors to external services outside of jormun
  - add multiple layers of cache
  - containerize everything
  - Artemis
  - Improve CI with at least docker tests (ed)
  - migration to ES 5/6