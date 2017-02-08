# Caching in Tincr #

This section attempts to explain Tincr's caching structure and justify the design decisions made.

In this context, a cache refers to an in-memory store of static data to provide quick and easy look-up. Tincr has no restrictions on the type used to store this data, though it is recommended to use types that can have low access times and are easily serialized. For this purpose, many of the caches which come prepackaged with Tincr use the `array` construct, which has O(1) access, can be dumped to file using the `puts` command, and read from file using the `read` command.
