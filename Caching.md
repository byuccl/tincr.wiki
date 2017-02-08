# Caching in Tincr #

This section attempts to explain Tincr's caching structure and justify the design decisions made.

In this context, a cache refers to an in-memory database that provides quick and easy look-up of static information that would otherwise be expensive to query from Vivado. Tincr has no restrictions on the type used to store this data, though it is recommended to use types that can have low access times and are easily serialized. For this purpose, many of the caches which come prepackaged with Tincr use the `array` construct, which has O(1) access, can be dumped to file using the `puts` command, and read from file using the `read` command.

Each cache has four scripts that can be implemented to control its behavior:

1. **Path**: *Required* Returns a list of strings that make a "path" to the cache. This list is used to create the cache's namespace and a file path if data persistence is employed.
1. **Generate**: *Optional* Populates the cache from scratch.
1. **Save** *Optional* Persists the cache to disk.
1. **Load** *Optional* Restores the cache from disk.
