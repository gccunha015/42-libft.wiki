## Description
Locates the first occurrence of `c` in `b`.

## Implementation
```c
void	*ft_memchr(const void *b, int c, size_t len)
{
	size_t	idx;

	idx = -1;
	while (++idx < len)
		if (((const unsigned char *) b)[idx] == (unsigned char) c)
			return ((void *) &b[idx]);
	return (NULL);
}
```

## References
* [memchr manual page](https://www.freebsd.org/cgi/man.cgi?query=memchr&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)