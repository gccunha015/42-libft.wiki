## Description
Writes the string `s`, followed by the new line character, to the file descriptor `fd`.

## Implementation
```c
void	ft_putendl_fd(char *s, int fd)
{
	ft_putstr_fd(s, fd);
	ft_putchar_fd('\n', fd);
}
```

## References
* [ft_putstr_fd](https://github.com/gccunha015/42-libft/wiki/ft_putstr_fd)
* [ft_putchar_fd](https://github.com/gccunha015/42-libft/wiki/ft_putchar_fd)