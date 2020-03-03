# Coding and Stylistic Conventions

## POD Types

* Double is preferred for time measured in seconds, where the value may be any value
* Float may be used for time measured in seconds, where the value is relative to the present time
* Float is preferred for gains and physical distances and velocities
* int64_t is preferred for frame and sample counts to facilitate calculations with negative values
* uint64_t is preferred for indexing into buffers
* size_t is preferred for memory sizes, whether it be bytes, words, or some other counter
* int is preferred for small counts
* loops should prefer the natural type reflecting the above.


## clang-format

There is a clang-format file at the root of the project. Code should be formatted with this file before committing. It is still a work in progress, and could change in the future.

