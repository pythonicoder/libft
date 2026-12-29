# libft

My own C library, written as the first project of the 42 curriculum.
It reimplements common libc functions and adds string helpers.

- **Characters:** ft_isalpha, ft_isdigit, ft_toupper, ...
- **Memory:** ft_memset, ft_memcpy, ft_memmove, ft_calloc, ...
- **Strings:** ft_strlen, ft_strlcpy, ft_split, ft_strjoin, ft_itoa, ...
- **Output:** ft_putchar_fd, ft_putstr_fd, ft_putnbr_fd, ...

## Usage

    make
    cc main.c libft.a -I. -o main
