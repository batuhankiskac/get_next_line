# get_next_line

A C function that reads a file descriptor one line at a time.

![Language: C](https://img.shields.io/badge/language-C-00599C) ![License: MIT](https://img.shields.io/badge/license-MIT-green) ![42 School](https://img.shields.io/badge/42-school%20project-000000)

## What it is

get_next_line is a [42 school](https://42.fr) project. The subject asks for a function

```c
char *get_next_line(int fd);
```

that returns the next line (including its trailing newline, if any) from `fd` on each call, and `NULL` at end of file or on error.
It is the classic exercise in static variables, dynamic allocation and buffered reading with `read()`.

## Features

- Line-by-line reading from files, standard input or any other file descriptor.
- Read size set at compile time through the `BUFFER_SIZE` macro (defaults to 42 if not defined).
- Leftover data after a newline is kept in a static variable between calls.
- Returns `NULL` for an invalid `fd` or a non-positive `BUFFER_SIZE`.
- Bonus: several file descriptors at once, through a `static char *line[4096]` table (descriptors from 0 to 4095).

## Tech stack

C, only `read`, `malloc` and `free` from the standard library; written to follow the 42 Norm.

## Project structure

```
get_next_line/
  get_next_line.c / .h              mandatory part
  get_next_line_utils.c             ft_strlen, ft_strjoin, ft_strchr
  get_next_line_bonus.c / _bonus.h  multiple file descriptors
  get_next_line_utils_bonus.c
```

## Usage

The repository has no Makefile and no `main`; compile the sources together with your own test program:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c \
   get_next_line/get_next_line.c get_next_line/get_next_line_utils.c -o gnl

# bonus (multiple file descriptors)
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c \
   get_next_line/get_next_line_bonus.c get_next_line/get_next_line_utils_bonus.c -o gnl_bonus
```

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int     fd = open("example.txt", O_RDONLY);
    char    *line;

    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

Try different buffer sizes (for example `-D BUFFER_SIZE=1` or a very large value) and check for leaks with `valgrind --leak-check=full`.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2024-2026 Batuhan Kıskaç.
