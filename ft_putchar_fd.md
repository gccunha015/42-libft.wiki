## Description
Writes the character `c` to the file descriptor `fd`.

## Implementation
```c
void	ft_putchar_fd(char c, int fd)
{
	write(fd, &c, 1);
}
```

## References
* [write manual page](https://www.freebsd.org/cgi/man.cgi?query=write&apropos=0&sektion=2&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)