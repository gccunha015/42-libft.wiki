## Description
Copies `len` bytes from `src` to `dst` avoiding overlapping problems.

## Implementation
```c
void	*ft_memmove(void *dst, const void *src, size_t len)
{
	// auxiliary pointer to 'dst'
	unsigned char		*p_dst;
	// auxiliary pointer to 'src'
	const unsigned char	*p_src;


	p_dst = dst;
	p_src = src;
	// checks if 'dst' is stored after 'src'
	if (dst > src)
		// copies the values of 'src' to 'dst' back to the front
		while (len--)
			p_dst[len] = p_src[len];
	// checks if 'dst' is stored before 'src'
	else if (dst < src)
		// copies the values of 'src' to 'dst' front to the back
		ft_memcpy(dst, src, len);
	// returns the original 'dst' memory location
	return (dst);
}
```

## References
* [memmove manual page](https://www.freebsd.org/cgi/man.cgi?query=memmove&apropos=0&sektion=3&manpath=FreeBSD+13.0-RELEASE+and+Ports&arch=default&format=html)
* [ft_memcpy](https://github.com/gccunha015/42-libft/wiki/ft_memcpy)