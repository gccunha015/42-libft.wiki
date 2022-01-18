## Description
Writes the integer `n` to the file descriptor `fd`.

## Implementation
```c
void	ft_putnbr_fd(int n, int fd)
{
	unsigned int	un;

	un = n;
	if (n < 0)
	{
		ft_putchar_fd('-', fd);
		un *= -1;
	}
	if (un > 9)
		ft_putnbr_fd(un / 10, fd);
	ft_putchar_fd((un % 10) + '0', fd);
}
```

## References
* [ft_putchar_fd](https://github.com/gccunha015/42-libft/wiki/ft_putchar_fd)