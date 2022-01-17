## Description
Writes `len` zero bytes to the string `b`.

## Implementation
```c
void	ft_bzero(void *b, size_t len)
{
	ft_memset(b, '\0', len);
}
```

## References
* [bzero manual page](https://www.freebsd.org/cgi/man.cgi?query=bzero&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_memset](https://github.com/gccunha015/42-libft/wiki/ft_memset)