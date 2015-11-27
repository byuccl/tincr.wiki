# Caching in Tincr #

A lot of thought went into the design of the caching mechanism in Tincr. This section seeks to explain Tincr's caching structure and justify the design decisions made.

To provide the user with quick access to information that is considered useful in the design of CAD tools in Vivado, Tincr stores this information across a number of caches. Each cache is populated the first time a call is made that particular cache (presumably by some command in the `::tincr::` namespace).

Currently, these caches are all generated from scratch each time Vivado is restarted or a different part is loaded. Efforts are under way to write this information to file in order to repopulate these caches more quickly.

...

As multiple caches can be populated using the same initialization procedure, the caching mechanism needed to be implemented in a way that was independent of methods that make calls to the caches. For this reason, the caching mechanism is contained within the `cache.tcl` file located within the `util` package.

...