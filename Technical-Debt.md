Less than ideal design and implementation that could be improved. Further details can be obtained by discussing on the mailing list.

## Core refactoring
* Break router.cc into smaller more manageable components.
* Abstract the various communication interfaces between the components of RTBkit.
  * Data / message structure versioning for backwards compatibility between components at different release levels.  Some changes currently require taking the whole stack offline to do a coordinated upgrade across all components.
* Evaluate [proxygen](https://github.com/facebook/proxygen) as a replacement for the HTTP server and client.

## Smaller improvements
* Allow a bidding agent to specify an account at bid time.
* Allow a bidding agent to only connect to a subset of routers to reduce cross-talk between servers.
* Unify and improve the configuration for the various RTBkit components.
* Document / resolve brittle unit tests known to fail sporadically or predictably under certain unsupported conditions (too few CPU cores):
  * ...
