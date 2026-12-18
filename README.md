*This project has been created as part of the 42 curriculum by admoufle.*

# get_next_line

## Description

A function that returns one line at a time from a file descriptor, whatever the
size of the buffer and the size of the line. It is the first project of the
cursus where state has to survive between calls: the function is called in a
loop and must remember what it has already read.

## Build

```sh
cc -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c
```

`BUFFER_SIZE` is set at compile time and can be as small as 1 or as large as
the system allows. The function must behave identically in both cases.

## Usage

```c
int  fd = open("file.txt", O_RDONLY);
char *line;

while ((line = get_next_line(fd)) != NULL)
{
    ft_putstr(line);
    free(line);
}
close(fd);
```

## What is implemented

- `get_next_line.c` — the mandatory version, one file descriptor at a time.
- `get_next_line_bonus.c` — the bonus version, which keeps an independent
  static buffer **per file descriptor**, so several files can be read
  interleaved.
- the `_utils` files hold the string helpers (join, substring, character
  search) needed by the parser.

## Notes

The static buffer is the whole difficulty: it holds the remainder of the last
read, and it must be freed and reset exactly once, when the file descriptor is
exhausted.
