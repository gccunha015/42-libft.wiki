## Description
Writes the string `s` to the file descriptor `fd`.

## Implementation
```c
void	ft_putstr_fd(char *s, int fd)
{
	while (s && *s)
		ft_putchar_fd(*(s++), fd);
}
```

## References
* [ft_putchar_fd](https://github.com/gccunha015/42-libft/wiki/ft_putchar_fd)