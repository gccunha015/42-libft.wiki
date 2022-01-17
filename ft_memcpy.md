## Description
Copies `len` bytes from `src` to `dst`.

## Implementation
```c
void	*ft_memcpy(void *dst, const void *src, size_t len)
{
	unsigned char		*p_dst;
	const unsigned char	*p_src;

	if (!dst && !src)
		return (NULL);
	p_dst = dst;
	p_src = src;
	while (len--)
		*(p_dst++) = *(p_src++);
	return (dst);
}
```

## References
* [memcpy manual page](https://www.freebsd.org/cgi/man.cgi?query=memcpy&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)