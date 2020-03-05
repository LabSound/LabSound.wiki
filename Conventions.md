# Coding and Stylistic Conventions

## POD Types

- [ ] double is preferred for temporal long counts measured in seconds
- [ ] int64_t is preferred for integer long counts, such as elapsed frame counts
- [ ] float may be used for durations less than a day, measured in seconds
- [ ] float is preferred for gains, angles, and physical distances and velocities
- [ ] size_t is preferred for memory sizes, whether it be bytes, words, or some other counter
- [ ] int is preferred for small counts
- [X] int is preferred for audio buffer frame indexing
- [ ] loops should prefer the natural type reflecting the above.

- [X] indicates code has been reviewed

## clang-format

There is a clang-format file at the root of the project. Code should be formatted with this file before committing. It is still a work in progress, and could change in the future.

