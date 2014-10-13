# Standard worflow  after a code modification

* after an accepted pull request (with a brief message and some unit test)
* we build a new version
* then launch the unit tests
* then launch the integration tests
* all of that after each pull request

And every 2 week, then the delivery on our platforms starts...

* evey 2 mondays, we got a quality-team who tests the new version in real condition during a week
* then Canal TP customers can test this new version in their front-end applications
* then our dream-exploitation-team deliver the baby on api.navitia.io after 2 weeks of real condition testing
* so every 2 tuesday (odd week), api.navitia.io is up-to-date with newer-1 [https://github.com/CanalTP/navitia/releases](github release branch) 

Of course, hotfix are delivered more often and in a quickest way.