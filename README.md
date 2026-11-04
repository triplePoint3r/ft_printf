# ft_printf

**Recreating the printf Function in C**

ft_printf is a custom implementation of the standard C `printf()` function, developed as part of the 42 School curriculum. The goal of this project is to understand variadic functions in C and learn how formatted output is handled internally.

The project involves parsing format strings, handling different data types, and implementing custom output conversions while working with variable argument lists using `va_list`, `va_start`, `va_arg`, and `va_end`.

The implementation provides a deeper understanding of string formatting, type conversion, and low-level output operations in C.

## Supported Conversions

| Specifier | Description |
|---|---|
| `%c` | Prints a single character |
| `%s` | Prints a string |
| `%p` | Prints a pointer address |
| `%d` | Prints a decimal integer |
| `%i` | Prints an integer |
| `%u` | Prints an unsigned decimal integer |
| `%x` | Prints a hexadecimal number (lowercase) |
| `%X` | Prints a hexadecimal number (uppercase) |
| `%%` | Prints a percent sign |

## Compilation

Clone the repository:

```bash
git clone <repository-url>
cd ft_printf
```

Compile the library:

```bash
make
```

## Usage

Include the project header in your source files:

```c
#include "ft_printf.h"
```

Compile your program with the library:

```bash
cc main.c libftprintf.a -o program
```


*Built from scratch in C.*