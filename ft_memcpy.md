## Description
Copies `len` bytes from `src` to `dst`.

## Implementation
```c
void	*ft_memcpy(void *dst, const void *src, size_t len)
{
	// auxiliary pointer to 'dst'
	unsigned char		*p_dst;
	// auxiliary pointer to 'src'
	const unsigned char	*p_src;

	// checks if 'dst' and 'src' are valid strings
	if (!dst && !src)
		return (NULL);
	p_dst = dst;
	p_src = src;
	// iterates 'src' and 'dst' 'len' times
	while (len--)
		// copies the value of 'src' to 'dst'
		*(p_dst++) = *(p_src++);
	// returns the first memory address of 'dst'
	return (dst);
}
```

## References
* [memcpy manual page](https://www.freebsd.org/cgi/man.cgi?query=memcpy&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)