*This project has been created as part of the 42 curriculum by thribeir.*

# get_next_line

A function that reads a file descriptor one line at a time, whatever the buffer size.

## Description

```c
char *get_next_line(int fd);
```

- Returns the next line, including the `\n` when there is one.
- Returns the last line even when the file does not end with `\n`.
- Returns `NULL` at the end of the file or on error.

The bonus version reads from several file descriptors at the same time without mixing their lines.

## Instructions

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```

For the bonus, compile the `*_bonus.c` files instead. `BUFFER_SIZE` can be any positive value, from 1 to a very large number.

## How it works

A `static` stash keeps what was read past the end of the current line. Each call reads `BUFFER_SIZE` bytes at a time until the stash holds a `\n` or the file ends, returns the line, and keeps the rest for the next call. The bonus keeps one stash per file descriptor.

## What I learned

- `static` variables and how state survives between calls.
- Reading with `read()` and handling partial reads.
- Avoiding memory leaks when a read fails in the middle of a line.

## Resources

- `man 2 read`
